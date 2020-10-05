You can list the active account name with this command:

gcloud auth list
You can list the project ID with this command:

gcloud config list project
Setting up the environment
Clone the Speech Analysis Framework source repository from the Cloud Shell

git clone https://github.com/GoogleCloudPlatform/dataflow-contact-center-speech-analysis.git
Task 1: Create a Cloud Storage Bucket

Create a Regional Cloud Storage bucket in us-central1 with a Standard storage class for the Audio Uploads.

gsutil mb gs://[BUCKET_NAME]/

gsutil mb -c standard -l us-central1 gs://gsp311-audio-files-upload-6188804123

Task 2: Create a Cloud Function

Create a Cloud Function to automatically process audio files when files are uploaded to the storage bucket.

In the cloned repo, within Cloud Shell, go to the saf-longrun-job-func directory and deploy the Cloud Function with following requirements:

Function to execute: safLongRunJobFunc

Region: us-central1

Runtime: nodejs8

Trigger Resource: YOUR_TRIGGER_BUCKET_NAME

Trigger Event: google.storage.object.finalize

 

gcloud functions deploy safLongRunJobFunc --region=us-central1 --stage-bucket=[YOUR_UPLOADED_AUDIO_FILES_BUCKET_NAME] --runtime=nodejs8 --trigger-event=google.storage.object.finalize --trigger-resource=[YOUR_UPLOADED_AUDIO_FILES_BUCKET_NAME]

 

gcloud functions deploy safLongRunJobFunc --region=us-central1 --stage-bucket=gsp311-audio-files-upload-618880412 --runtime=nodejs8 --trigger-event=google.storage.object.finalize --trigger-resource=gsp311-audio-files-upload-6188804123

 

Or

Bucket - qwiklabs-gcp-04-502f6df25e29

gcloud functions deploy safLongRunJobFunc \
--runtime nodejs8 \
--trigger-resource qwiklabs-gcp-04-502f6df25e29 \
--trigger-event google.storage.object.finalize
Task 3: Create a BigQuery Dataset
Navigate to BigQuery, click on CREATE DATASET.

Assign a Dataset ID, e.g. lab.

Click Create dataset.

bq --location=location mk \
--dataset \
--default_table_expiration integer1 \
--default_partition_expiration integer2 \
--description description \
project_id:dataset
Create a BigQuery Dataset

bq mk [YOUR_BIG_QUERY_DATABASE_NAME]
Task 4: Create Cloud Pub/Sub Topic
Navigate to Pub/Sub > Topics, click on CREATE TOPIC.

Assign a Topic ID, e.g. speech2text.

Click Create Topic

 

Create Cloud Pub/Sub Topic

gcloud pubsub topics create [YOUR_TOPIC_NAME]
Task 5: Create a Cloud Storage Bucket for Staging Contents
Navigate to Cloud Storage, click on the bucket created in Task 1.

Create a folder called DFaudio in the bucket.

 

Task 6: Deploy a Cloud Dataflow Pipeline
In the Cloud Shell, run the following commands to deploy the Dataflow pipeline

cd dataflow-contact-center-speech-analysis/saf-longrun-job-dataflow

python -m virtualenv env -p python3
source env/bin/activate
pip install apache-beam[gcp]
pip install dateparser

export PROJECT_ID=[YOUR_PROJECT_ID]
export TOPIC_NAME=speech2text
export BUCKET_NAME=[YOUR_BUCKET_NAME]
export DATASET_NAME=lab
export TABLE_NAME=transcript

python3 saflongrunjobdataflow.py --project=$PROJECT_ID --input_topic=projects/$PROJECT_ID/topics/$TOPIC_NAME --runner=DataflowRunner --region=us-central1 --temp_location=gs://$BUCKET_NAME/tmp --output_bigquery=$DATASET_NAME.$TABLE_NAME --requirements_file="requirements.txt"



export PROJECT_ID=qwiklabs-gcp-01-a6379bf5dee5
export TOPIC_NAME=speech2text
export BUCKET_NAME=gsp311-audio-files-upload-6188804123 

export DATASET_NAME=saf

export TABLE_NAME=transcript

 



python3 saflongrunjobdataflow.py --project=$PROJECT_ID --input_topic=projects/$PROJECT_ID/topics/$TOPIC_NAME --runner=DataflowRunner --region=us-central1 --temp_location=gs://$BUCKET_NAME/tmp --output_bigquery=$DATASET_NAME.$TABLE_NAME --requirements_file="requirements.txt"

Task 7: Upload Sample Audio Files for Processing
Upload the sample audio files into your Audio Uploads Bucket to be processed by Cloud Functions and Dataflow.

Hints for using gsutil

# mono flac audio sample 

gsutil -h x-goog-meta-dlp:false -h x-goog-meta-callid:1234567 -h x-goog-meta-stereo:false -h x-goog-meta-pubsubtopicname:speech2text -h x-goog-meta-year:2019 -h x-goog-meta-month:11 -h x-goog-meta-day:06 -h x-goog-meta-starttime:1116 cp gs://qwiklabs-bucket-gsp311/speech_commercial_mono.flac gs://gsp311-audio-files-upload-618880412

 

# stereo wav audio sample 

gsutil -h x-goog-meta-dlp:false -h x-goog-meta-callid:1234567 -h x-goog-meta-stereo:true -h x-goog-meta-pubsubtopicname:speech2text -h x-goog-meta-year:2019 -h x-goog-meta-month:11 -h x-goog-meta-day:06 -h x-goog-meta-starttime:1116 cp gs://qwiklabs-bucket-gsp311/speech_commercial_stereo.wav gs://gsp311-audio-files-upload-618880412

 

After a few minutes you will be able to see the data in BigQuery.

Sample select statements that can be executed in the BigQuery console.

-- Order Natural Language Entities for all records
SELECT
  *
FROM (
  SELECT
    entities.name,
    entities.type,
    COUNT(entities.name) AS count
  FROM
    `[YOUR_PROJECT_ID].[YOUR_DATASET].[YOUR_TABLE]`,
    UNNEST(entities) entities
  GROUP BY
    entities.name,
    entities.type
  ORDER BY
    count DESC )
    
    
-- List word, start time, end time, speaker tag and confidence for all records
SELECT
  ARRAY(
  SELECT
    AS STRUCT word,
    startSecs,
    endSecs,
    speakertag,
    confidence
  FROM
    UNNEST(words)) transcript
FROM
  `[YOUR_PROJECT_ID].[YOUR_DATASET].[YOUR_TABLE]`
  
  
-- Search Transcript with a regular expression
SELECT
  transcript,
  fileid,
  callid,
  year,
  month,
  day,
  sentimentscore,
  magnitude,
  date,
  silencesecs
FROM
  `[YOUR_PROJECT_ID].[YOUR_DATASET].[YOUR_TABLE]`
WHERE
  (REGEXP_CONTAINS(transcript, '(?i) [YOUR_WORD]' ))
https://github.com/GoogleCloudPlatform/dataflow-contact-center-speech-analysis - Connect to preview 

SELECT * FROM `[YOUR_PROJECT_ID].[DATASET_NAME].[TABLE]`

qwiklabs-gcp-04-502f6df25e29

SELECT * FROM `qwiklabs-gcp-04-502f6df25e29.lab.transcript`