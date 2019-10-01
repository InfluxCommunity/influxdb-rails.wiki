This is a guide how you can use the sample dashboard we include to try out things in development.

1. In the [Dockerfile](https://github.com/influxdata/influxdb-rails/blob/master/sample-dashboard/Dockerfile#L19) that is used to build the sample app, point to your fork/branch for installing the gem form git:
  ```
  RUN echo 'gem "influxdb-rails", :git => "https://github.com/YOURACCOUNT/influxdb-rails/", :branch => "YOURBRANCH"' >> Gemfile
  ```
2. Inside the `sample-dashboard` directory, rebuild the docker image with
  ```
  docker build -t hennevogel/influxdb-rails-sample .
  ```
3. Run the sample up based on your code with `docker-compose up`
