#This is a Dockerfile for a Node.js app ("catalogue" microservice that talks to MongoDB). Each instruction 
#builds a layer of the container image, top to bottom:
FROM node:20
WORKDIR /opt/server
COPY package.json .
COPY *.js .
RUN npm install
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node","server.js"]

    
#docker pull node:20