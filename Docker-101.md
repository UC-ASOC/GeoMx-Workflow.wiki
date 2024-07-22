### 1. Create an image
`docker build --no-cache --tag ucasoc/geomx-workflow .`

### 2. Push the image to DockerHub
`docker push ucasoc/geomx-workflow`

### 3. Run the Docker app
`docker run --interactive --tty --rm --volume WORKING_DIRECTORY:/home/rstudio/analysis --volume YAML_DIR/config.yaml:/home/rstudio/analysis/config.yaml ucasoc/geomx-workflow`

### 4. Interactive mode with an R interface
`docker run -it --rm ucasoc/geomx-workflow R`
