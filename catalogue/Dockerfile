FROM node:24-alpine AS builder
WORKDIR /dist
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/catalogue-v4.zip /tmp/
RUN apk add --no-cache unzip && unzip /tmp/catalogue-v4.zip -d .
RUN npm install


FROM node:24-alpine
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
COPY --from=builder --chown=roboshop:roboshop /dist/ .
USER roboshop
CMD ["node", "server.js"]



 
