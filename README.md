import langchain_google_genai
import google.generativeai as genai
import os
from dotenv import load_dotenv
load_dotenv()
gemini_api_key =os.getenv('YOUR_API_KEY')
os.environ['GOOGLE_API_KEY']=gemini_api_key

from langchain_google_genai import GoogleGenerativeAI

llm = GoogleGenerativeAI(model="gemini-2.5-pro")
llm.invoke("A HINDU RASTRA")
