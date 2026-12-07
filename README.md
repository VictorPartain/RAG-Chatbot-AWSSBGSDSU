# RAG-Chatbot-AWSSBGSDSU
A workshop building a simple RAG chatbot for my AWS Student Builder Group 


Upload Study Notes: Create a private S3 bucket sdsu-notes-<yourname> and upload a plain text file named lecture_notes.txt containing copied notes or a syllabus.

Enable Model Access: Open Amazon Bedrock (us-east-1) → Model access → Enable Amazon Nova Micro.

Create Lambda Function: Open Lambda → Create function → Name: ai-study-buddy → Runtime: Python 3.12.

Update Timeout & Permissions: Go to Configuration → General configuration → Set Timeout to 30 seconds. Go to Permissions → Click the execution role → Attach inline policy using lambda-bedrock-policy.json.

Deploy & Test: Paste lambda_function.py into the code editor (update BUCKET_NAME), click Deploy, and enable a Function URL (Auth type: NONE + CORS enabled) to test via curl or Postman:

Bash
curl -X POST YOUR_FUNCTION_URL -H "Content-Type: application/json" -d '{"question": "What are the top 3 exam topics?"}'
