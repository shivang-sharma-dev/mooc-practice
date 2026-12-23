FROM ubuntu:24.04

WORKDIR /app

COPY script.sh /app/

RUN apt-get update && apt-get install -y curl 


CMD [ "./script.sh" ]