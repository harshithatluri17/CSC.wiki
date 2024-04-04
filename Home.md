# TEXT EXTRACTION USING AWS TEXTRACT AND INTEGRATION WITH TELEGRAM

## Telegram Bot Python Code (Python anywhere)

```python
from telegram.ext import Updater, CommandHandler, MessageHandler, Filters
import requests
import os
# Replace 'your_bot_token' with your actual bot token
TOKEN = '7147499817:AAFVheTtaPDg2slHpFkJO-v7huwhregkewo'

def start(update, context):
    context.bot.send_message(chat_id=update.effective_chat.id, text="Hello! Send me an image to upload.")

def handle_image(update, context):
    # Check if the message contains a photo
    print("in handle_image")

    if update.message.photo:
        try:
            # Get the file ID of the image
            file_id = update.message.photo[-1].file_id
            # Get the file path from Telegram servers
            file_path = context.bot.get_file(file_id).file_path
            print(file_path)
            # Download the image file
            image_url= file_path
            url = image_url
            filename = str(update.effective_chat.id)+ '---' + os.path.basename(url)
            print(filename)
            print(image_url)
            image_file = requests.get(image_url)
            image_file.raise_for_status()  # Raise an exception for non-2xx status codes from Telegram API

            # Get image content type (optional, for more accurate content-type)
            content_type = image_file.headers.get('Content-Type', 'image/jpeg')
            if content_type == 'image/png':
                file_extension = 'png'
            else:
                file_extension = 'jpg'

            # Prepare the PUT request
            bucket='cscprojectdemo'
            response = api_url = f'https://2kn3e1m7wj.execute-api.us-east-1.amazonaws.com/demo/{bucket}/{filename}'  # Replace with your API URL
            print(response)
            files = {'image': (f'image.{file_extension}', image_file.content, content_type)}  # Adjust content type if needed
            try:

                response = requests.put(api_url, data=image_file.content,headers=image_file.headers)
                response.raise_for_status()  # Raise an exception for non-2xx status codes
                # Handle successful upload
                context.bot.send_message(chat_id=update.effective_chat.id, text='Image uploaded successfully!\n Please Wait! The image is getting processed....')
            except requests.exceptions.RequestException as e:
                # Handle errors from API request
                context.bot.send_message(chat_id=update.effective_chat.id, text=f'An error occurred while uploading the image: {e}')
        except Exception as e:  # Catch any other exceptions (e.g., from Telegram API calls)
            context.bot.send_message(chat_id=update.effective_chat.id, text=f'An unexpected error occurred: {e}')
    else:
        context.bot.send_message(chat_id=update.effective_chat.id, text='Please send an image.')


def main():
    updater = Updater(token=TOKEN, use_context=True)
    dp = updater.dispatcher

    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(MessageHandler(Filters.photo, handle_image))  # Use Filters.photo instead of filters.PHOTO

    updater.start_polling()
    updater.idle()

if name == '__main__':
    main()
```


## AWS Lambda Python Code 
```python
import json
import boto3
import http.client
import re
# Create an S3 client outside of the lambda_handler function
def lambda_handler(event, context):
    bucket_name = event['Records'][0]['s3']['bucket']['name']
    object_key = event['Records'][0]['s3']['object']['key']
    textract_client = boto3.client('textract')
    
    # Start text detection job
    response = textract_client.start_document_text_detection(
        DocumentLocation={
            'S3Object': {
                'Bucket': bucket_name,
                'Name': object_key
            }
        }
    )
    job_id = response['JobId']
    print(f'Textract job started. Job ID: {job_id}')

    # Wait for the Textract job to complete
    while True:
        job_status = textract_client.get_document_text_detection(JobId=job_id)
        status = job_status['JobStatus']
        
        if status in ['SUCCEEDED', 'FAILED']:
            break
    print(job_status['Blocks'])
    extracted_content=''
    if status == 'SUCCEEDED':
        lines = []
        for block in job_status['Blocks']:
            if block['BlockType'] == 'LINE':
                lines.append(block['Text'])
        
        print("Extracted Lines:")
        for line in lines:
            # print(line)
            extracted_content= f"{extracted_content}\n" + f"{line}\n"
        print(extracted_content)
        
        
        pattern = r'(\d+)---'
        print(event)
        print(object_key)
        # Search for the pattern in the input string
        match = re.search(pattern, object_key)
        chat_id = match.group(1)
        
        dynamodb_client = boto3.resource('dynamodb')
        dynamo_table = dynamodb_client.Table('project-table')
        data={
            'id': object_key,
            'extracted_text':extracted_content
        }
        table_name='project-table'
        response = dynamo_table.put_item(Item=data)
        response=send_telegram_message(chat_id,extracted_content)
        return response
        
    
    return "Failed to extract text. Try Again"
    
    
def send_telegram_message(chat_id, text):
    
    telegram_bot_token = "7147499817:AAFVheTtaPDg2slHpFkJO-v7huwhregkewo"
    host = "api.telegram.org"
    path = f"/bot{telegram_bot_token}/sendMessage"

    connection = http.client.HTTPSConnection(host)
    
    headers = {"Content-type": "application/json"}
    payload = {
        "chat_id": chat_id,
        "text": text
    }

    connection.request("POST", path, body=json.dumps(payload), headers=headers)
    response = connection.getresponse()

    # Read and print the response
    response_data = response.read().decode("utf-8")
    print(response_data)

    connection.close()
    return response_data

```
