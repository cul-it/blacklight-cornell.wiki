1. <a href="#ui_develop">UI Development</a>
2. <a href="#yaml_alerts">Yaml Alerts<a/>

<a name="ui_develop" />

## UI Development

It is possible to run container in development mode which would allow one to make updates to UI elements from IDE of your choice and have it reflected immeditately.\
Stop any running container instance and start it with -d flag.

    ./run.sh -dr RAILS_ENV_FILE

Above commmand will mount the blacklight-cornell directory to the container and start rails from that instead of the contents from the container.

<a name="yaml_alerts" />

## Managing YAML alerts yaml file

The YAML alerts feature works by putting a yaml file in blacklight-cornell directory.\
It does not work in containerized environment, however, as we don't allow direct shell access to running containers.\
We updated the container to support cronjob to alleviate this.\
The image runs a cron script to fetch YAML file from S3 - s3://container-discovery/alerts/alerts.yml.\
If it finds the file, it will download it to `blacklight-cornell/alerts.yml`.\
If it doesn't find the file and a local alerts.yml file exists, it will delete it.

To manage the yaml file, a simple helper script can be found at blacklight-cornell/yaml_alerts directory.

    ./manage_yaml_alerts.rb -f YAML_ALERTS_FILE_TO_DISPLAY
    ./manage_yaml_alerts.rb -d

The -d flag will delete the alerts file in the S3 bucket.

When running the container image locally, one provides rails env file dicretly.\
To test YAML alerts locally, you need to provide AWS credentials to the run script instead.

    ./run.sh -ca /PATH_TO_AWS_CREDENTIALS
    ./manage_yaml_alerts.rb -f YAML_ALERTS_FILE_TO_DISPLAY
    ./manage_yaml_alerts.rb -d

The -c flag enables cronjob to run.\
After the container is running, one can manage the alerts file for the local testing.
