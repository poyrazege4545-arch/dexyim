from fastapi import FastAPI, APIRouter, HTTPException
from dotenv import load_dotenv
from starlette.middleware.cors import CORSMiddleware
from motor.motor_asyncio import AsyncIOMotorClient
import os
import logging
from pathlib import Path
from pydantic import BaseModel, Field, ConfigDict
from typing import List
import uuid
from datetime import datetime, timezone

ROOT_DIR = Path(__file__).parent
load_dotenv(ROOT_DIR / ".env")

mongo_url = os.environ["MONGO_URL"]
client = AsyncIOMotorClient(mongo_url)
db = client[os.environ["DB_NAME"]]

app = FastAPI()
api_router = APIRouter(prefix="/api")


# ---------------- MODELLER ----------------

class StatusCheck(BaseModel):
    model_config = ConfigDict(extra="ignore")
    
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    client_name: str
    timestamp: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))


class StatusCheckCreate(BaseModel):
    client_name: str



# -------- PROMO MODELLERİ ---------

class Promo(BaseModel):
    model_config = ConfigDict(extra="ignore")
    
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    instagram_username: str
    custom_message: str
    share_link: str
    view_count: int = 0
    created_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))


class PromoCreate(BaseModel):
    instagram_username: str
    custom_message: str



# ---------------- ROUTES ----------------

@api_router.get("/")
async def root():
    return {"message": "Hello World"}


# Status
@api_router.post("/status", response_model=StatusCheck)
async def create_status_check(input: StatusCheckCreate):
    status_obj = StatusCheck(**input.model_dump())
    doc = status_obj.model_dump()
    doc["timestamp"] = doc["timestamp"].isoformat()
    
    await db.status_checks.insert_one(doc)
    return status_obj


@api_router.get("/status", response_model=List[StatusCheck])
async def get_status_checks():
    items = await db.status_checks.find({}, {"_id": 0}).to_list(1000)
    for item in items:
        if isinstance(item["timestamp"], str):
            item["timestamp"] = datetime.fromisoformat(item["timestamp"])
    return items



# -------- PROMO ENDPOINTLERİ ---------

@api_router.post("/promo", response_model=Promo)
async def create_promo(input: PromoCreate):
    share_id = str(uuid.uuid4())
    promo = Promo(
        instagram_username=input.instagram_username,
        custom_message=input.custom_message,
        share_link=f"/promo/{share_id}"
    )
    
    doc = promo.model_dump()
    doc["created_at"] = doc["created_at"].isoformat()

    await db.promos.insert_one(doc)
    return promo


@api_router.get("/promo/{share_id}", response_model=Promo)
async def get_promo(share_id: str):
    promo = await db.promos.find_one({"share_link": f"/promo/{share_id}"}, {"_id": 0})
    if not promo:
        raise HTTPException(status_code=404, detail="Promo bulunamadı")
    
    promo["created_at"] = datetime.fromisoformat(promo["created_at"])
    return promo


@api_router.put("/promo/{share_id}/view")
async def increase_view(share_id: str):
    result = await db.promos.update_one(
        {"share_link": f"/promo/{share_id}"},
        {"$inc": {"view_count": 1}}
    )

    if result.modified_count == 0:
        raise HTTPException(status_code=404, detail="Promo bulunamadı")
    
    return {"message": "View arttırıldı"}



# Middleware
app.include_router(api_router)

app.add_middleware(
    CORSMiddleware,
    allow_credentials=True,
    allow_origins=os.environ.get("CORS_ORIGINS", "*").split(","),
    allow_methods=["*"],
    allow_headers=["*"],
)


# Shutdown
@app.on_event("shutdown")
async def shutdown_db_client():
    client.close()


# Logger
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
