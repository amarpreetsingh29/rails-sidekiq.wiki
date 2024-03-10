Welcome to the rails-sidekiq wiki!

ETL processing in a RubyOnRails backend using Sidekiq. E -> T -> L is described as below:
* Extract - Extract the data from a data source(eg. CSV file etc)
* Transform - Transform raw data into desired state (eg. Mapping raw values to internal values etc.)
* Load - Persist the data into a database OR any other action(send webhooks etc.) as desired

Let me explain this with how this is implemented in the current application. The process starts with Extract job and goes as below:
- ExtractJob iterates over the CSV file line by line and schedules Transform job for each of the row
- TransformJob does the required transformation on the csv row values and schedules LoadJob
- LoadJob persists the row values into the database


As clearly visible from above, each step holds vital importance in the entire pipeline for processing a single record. The ideal approach in ETL processing, is that each job is scheduled to process exactly 1 record.

There are few advantages of this approach:
* It can be easily scaled to process CSV files of any size
* Each job is isolated and is easily traceable.
* This can be easily scaled depending on the infrastructure available(More on this will be shared in a medium article)
