### Description:

The project uses docker containers to setup the services required. The docker has 5 containers which uses the different images. It contains a Elasticsearch, postgres, streamlit, mage and grafana.

Steps to setup the project in local:

- If you have installed make command mentioned in the home page. Then you can run the following commands to setup the project in local.

    1. Open a new terminal window.
    2. copy and paste or execute the following command in the terminal window

        ```    make build    ```

    3. This process will take around 8 minutes to complete. (Depends on the kind of machine you have)
    4. Once you see the container names and the status as started, you go to [Mage UI](http:://localhost:6789/) to verify if docker has started or not.
    5. Also you can check if all containers of the docker are running fine or not by running the following command

        ```   docker-compose ps ```

        This command will return the status of the containers. The STATUS column in the output should say "Up <time in mins/seconds>" for all containers.

    6. Next run the following command to enter into the streamlit container.

        ```   docker-compose exec streamlit bash ```

    7. Run the following command to initialize the database.

        ``` python app/prep.py  ```

        - This command creates the database and the tables required.

    8. Go to your browser and open [Mage UI](http:://localhost:6789/). We need to run the pipeline to build our Knowledge base.
    9. Go to the pipelines tab from the left menu. This should list 2 pipelines.
    10. Click on extract_mobile_specifications_data, Click on **Run@once** button. Click on **Run now**. This will start the web scraping process. This takes around 20 - 25 minutes to run. Sit back and relax :) .
    11. Once this completes, You can verify, that it would have created a new file in data-extraction folder in the codebase. This repo already contains the data for back up purposes. But if the pipeline runs successfully, then you can check the last modified date of the file to verify the file creation.

- If you do not have make command in the local, then follow the steps mentioned below to setup the project in local.