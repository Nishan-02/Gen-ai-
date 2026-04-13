# ================================
# IPC Chatbot using Official PDF
# ================================

import pdfplumber
import requests
import os
from dotenv import load_dotenv
from openai import OpenAI


# -------------------------------
# 1. Download IPC PDF
# -------------------------------

def download_ipc_pdf():
    url = "https://legislative.gov.in/sites/default/files/A1860-45.pdf"
    
    print("Downloading IPC Document...")
    response = requests.get(url, stream=True)
    
    with open("ipc.pdf", "wb") as file:
        file.write(response.content)
        
    print("IPC PDF Downloaded Successfully!")


# -------------------------------
# 2. Extract Text from PDF
# -------------------------------

def extract_ipc_text():

    print("Extracting text from IPC document...")
    
    text = ""
    
    with pdfplumber.open("ipc.pdf") as pdf:
        for page in pdf.pages:
            page_text = page.extract_text()
            
            if page_text:
                text += page_text + "\n"
                
    print("Text Extraction Completed!")
    
    return text


# -------------------------------
# 3. IPC Chatbot
# -------------------------------

def ipc_chatbot(ipc_text):

    load_dotenv()
    
    client = OpenAI(
        api_key=os.getenv("OPENAI_API_KEY")
    )
    
    print("\n===============================")
    print(" Welcome to IPC Chatbot")
    print("===============================")
    
    print("Ask questions like:")
    print("• What is section 420?")
    print("• Punishment for murder?")
    print("• Explain theft in IPC")
    print("Type 'quit' to exit\n")
    
    
    while True:
        
        query = input("You: ")
        
        if query.lower() in ["quit", "exit"]:
            print("Goodbye!")
            break
        
        
        prompt = f"""
        You are an expert on Indian Penal Code.
        
        Answer using below IPC content.
        
        IPC Text:
        {ipc_text[:15000]}
        
        Question:
        {query}
        
        Give:
        - Section number
        - Explanation
        - Punishment
        """
        
        
        response = client.chat.completions.create(
            model="gpt-3.5-turbo",
            messages=[
                {"role": "user", "content": prompt}
            ]
        )
        
        
        answer = response.choices[0].message.content
        
        print("\nBot:", answer)
        print()


# -------------------------------
# Main Program
# -------------------------------

def main():
    
    # Step 1 Download PDF
    download_ipc_pdf()
    
    # Step 2 Extract Text
    ipc_text = extract_ipc_text()
    
    # Step 3 Run Chatbot
    ipc_chatbot(ipc_text)


# Run Program

if __name__ == "__main__":
    main()
