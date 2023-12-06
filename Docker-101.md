### 1. Create an image
`docker build --no-cache --tag lootpiz/geomx-workflow .`

### 2. Push the image to DockerHub
`docker push lootpiz/geomx-workflow`

### 3. Run the Docker app
`docker run --interactive --tty --rm --volume WORKING_DIRECTORY:/home/rstudio/analysis --volume YAML_DIR/config.yaml:/home/rstudio/analysis/config.yaml lootpiz/geomx-workflow`

### 4. Interactive mode with an R interface
`docker run -it --rm lootpiz/geomx-workflow R`
