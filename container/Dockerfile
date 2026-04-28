FROM node:current-alpine

RUN mkdir -p /home/node/fvtt
RUN mkdir -p /home/node/fvttdata

WORKDIR /home/node/fvtt

EXPOSE 30000
CMD ["node", "./main.js", "--dataPath=/home/node/fvttdata"]