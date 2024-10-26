### Description:

The project uses docker containers to setup the services required. The docker has 5 containers which uses the different images. It contains a Elasticsearch, postgres, streamlit, mage and grafana.

Steps to setup the project in local:

#### Setup with Make

If you have installed make command mentioned in the home page. Then you can run the following commands to setup the project in local.


0. Open [Hugging Face](https://huggingface.co/). Create an account. Go to Authentication page and create an API key. Save this API key as it has to be added in the env file which you will create in next step.

1. Create .env file in project folder and Copy the data env.example to .env file.

2. Open a new terminal window.

3. copy and paste or execute the following command in the terminal window
```
    make build
```
4. This process will take around 8 minutes to complete. (Depends on the kind of machine you have)
5. Once you see the container names and the status as started, you go to [Mage UI](http:://localhost:6789/) to verify if docker has started or not.
6. Also you can check if all containers of the docker are running fine or not by running the following command
```
    docker-compose ps
```
This command will return the status of the containers. The STATUS column in the output should say "Up <time in mins/seconds>" for all containers.

7. Next run the following command to enter into the streamlit container.
```
docker-compose exec streamlit bash
```
8. Run the following command to initialize the database.
```
python app/prep.py
```
This command creates the database and the tables required.

9. Go to your browser and open [Mage UI](http:://localhost:6789/). We need to run the pipeline to build our Knowledge base.

10. Go to the pipelines tab from the left menu. This should list 2 pipelines.

11. Click on extract_mobile_specifications_data, Click on **Run@once** button. Click on **Run now**. This will start the web scraping process. This takes around 20 - 25 minutes to run. Sit back and relax :) .

12. Once this completes, You can verify, that it would have created a new file in data-extraction folder in the codebase. This repo already contains the data for back up purposes. But if the pipeline runs successfully, then you can check the last modified date of the file to verify the file creation.

13. Go back to the pipelines tab from the left menu and Click on load_mobile_specs_data_to_elastic pipeline. Click on **Run@once** button. Click on **Run now**. This will start the web scraping process. This takes around 50 minutes to run. Sit back and relax :) . This pipeline indexes the data to Elasticsearch.

14. Once this pipeline is completed, Open a new terminal window and go to the directory where the project is cloned. Run the following command
```
make start_server
```

If the above command fails with an error, then execute the following commands one after the other.

    pipenv shell
    pipenv install --system --deploy
    python encode_server/input_encoder.py

This should start a Flask server at Flask server - [http:://localhost:5000/]

15. Once the flask server has started, You can go to Streamlit UI - [http:://localhost:8501/] to load the UI for bot.

16. Following are some example prompts that works the best with the LLM.

    - What  are the specifcations of samsung-galaxy-quantum-5
    - Give the list of all Apple phones present.

Note: This LLM is not tested to 100%. The LLM sometimes assumes an extra question. Might be due to the prompt template I am using. But I did not have the time to tune it completely.

17. Finally you can see the grafana dashboard at this URL Grafana - (http:://localhost:3000/). Change the password to your liking and login to the dashboard.

18. Navigate to dashboards from the left menu. then follow the process to import a new dashboard

    Create a new Data source.

    - Click on Data source from the left menu

    - Click on add a new data source.

    - Select Postgres

    - Enter postgres as the hostname

    - Enter your_username as username

    - Enter your_password as password

    - Enter gadget_spec_assistant as database name

    - Disable the SSL mode.

    - Click on Save and test to verify the connection.


    - Click on Create a new Dashboard

    - Click on Import dashboard

    - Click on Upload option

    - Upload the JSON file from the monitoring folder in the project repo.

    - Once the Dashboard is uploaded, if it does not show any data, then click on the 3 dots on the visualizations and click edit. Click on Run query on the bottom panel where you can see the query. This should show the data.

    - Run the query to check if data is getting loaded, then change the query back to what it was to see the data getting loaded.

    - Click on apply option to see the viz on the dashboard.




***


#### Setup without Make command

If you do not have make command in the local, then follow the steps mentioned below to setup the project in local.

1. If you do not have make command in your local. Then open a terminal window. cd to the directory where the project is cloned and Run the following command
```
    docker-compose up -d --build
```
The above takes around 10 minutes to build all docker containers. Then follow the instructions in the above section from point 4 to point 12.

2. Once you complete step 12. You can open a new terminal and run the following commands to start the flask server.
```
    pipenv shell
    pipenv install --system --deploy
    python encode_server/input_encoder.py
```
This should start a Flask server at [Flask server](http:://localhost:5000/). Then continue with next steps from Step 14 of above section.


Errors to expect:

if the flask server does not start due to torch package issue, then run the following commands to fix it:

    pip uninstall torch
    pip install torch

Now you can try running the following command to start the Flask server:

    python encode_server/input_encoder.py
