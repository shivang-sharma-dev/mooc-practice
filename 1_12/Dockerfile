FROM ubuntu

WORKDIR /react-app

RUN apt-get update && apt-get install -y curl ca-certificates

RUN curl -fsSL https://deb.nodesource.com/setup_16.x | bash - \
    && apt-get install -y nodejs

RUN node -v && npm -v

COPY package*.json /react-app/

RUN npm install

COPY . /react-app/

RUN npm run build 

RUN npm install -g serve

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]



