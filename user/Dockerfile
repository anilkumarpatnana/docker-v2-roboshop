FROM node:24-alpine AS builder
WORKDIR /dist
ADD  https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/user-v4.zip /tmp/
RUN unzip /tmp/user-v4.zip -d . && npm install


FROM node:24-alpine
WORKDIR /app
COPY --from=builder /dist/ .
RUN addgroup -S roboshop && adduser -S -s /sbin/nologin -G roboshop roboshop &&  chown -R  roboshop:roboshop /app/
USER roboshop
EXPOSE 8080
CMD ["node", "server.js"]
