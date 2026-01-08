1. <a href="#tests">Running tests via Docker</a>
2. <a href="#parallel">Parallel testing</a>
3. <a href="#rspec">Running RSPEC tests</a>
4. <a href="#inside_container">Running tests inside running Docker container</a>
5. <a href="#trouble_shooting">Trouble shooting</a>

<a name="tests" />

## Running tests via Docker

You can run tests via Docker in two steps.\
You first have to build the test image.\
You can specify test set with -f flag.\
Without the f flag, it will run all of the tests.

    ./build_test.sh
    ./run_test.sh -r RAILS_ENV_FILE
    ./run_test.sh -r RAILS_ENV_FILE -f features/assumption/assume.feature

<a name="parallel" />

## Parallel testing

Cucumber tests can be configured to run in parallel to speed up the test suite.

To run tests in parallel:

* Update constant `NUM_PROCESSES=1` in  `jenkins/cucumber-features.sh` to the number of processes you want to run in parallel.
* Currently, Jenkins has a maximum of 4 processes.
* Set to `NUM_PROCESSES=$(nproc --all)` to use all available processors.

<a name="rspec" />

## Running RSPEC tests

You can run RSPEC tests via Docker by supplying -s flag.\
You can specify test set with -f flag.\
Without the f flag, it will run all of the tests.

    ./run_test.sh -sr RAILS_ENV_FILE
    ./run_test.sh -sr RAILS_ENV_FILE -f spec/helpers/advanced_helper_spec.rb

<a name="inside_container" />

## Running tests inside running Docker container

Running test directly as above will require you to build the test image each time you make a change to the test suite you are working on.\
You can ssh into the test container and make changes and run tests interactively.\
In the interacitve mode, -f parameter will be ignored if provided.\
When you log into the running container, the prompt will show that your are logged in as root on the container id and that your are inside /workspaces/blacklight-cornell directory, e.g. root@CONTAINER_ID:/workspaces/blacklight-cornell#\
You can either specify a test feature at the end or run all of the tests without any arguments.

    ./run_test.sh -ir RAILS_ENV_FILE
    root@###:/workspaces/blacklight-cornell# ./jenkins-opts.sh
    root@###:/workspaces/blacklight-cornell# ./jenkins-opts.sh features/assumption/assume.feature
    root@###:/workspaces/blacklight-cornell# bundle exec rspec
    root@###:/workspaces/blacklight-cornell# bundle exec rspec spec/helpers/advanced_helper_spec.rb

Interactive mode does more than running tests inside the container, however.\
It mounts the source directory to /workspaces/blacklight-cornell and any changes will be reflected immediately without having to rebuild the test image.\
The /blacklight-cornell directory contains the source files from the container itself.\
After you start an interactive session, you can log into the running test instance from different terminal by simply calling the test script without any arguments.\
The same applies to rails app - after you start the rails app with run.sh, you can run run.sh without any arguments to log into the running container.

<a name="trouble_shooting" />

## Trouble shooting

#### Test starts to randomly fail
We have experienced random test failures after dockerizing the tests.\
It turned out to be resource problem.\
Try increasing resources to Docker from the Docker Desktop.\
Go to settings (gear icon) -> Resources -> Advanced and adjust settings.
