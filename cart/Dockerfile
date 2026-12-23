FROM node:24-alpine AS builder
WORKDIR /dist
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/cart-v4.zip  /tmp/
RUN apk add --no-cache unzip && unzip /tmp/cart-v4.zip -d . && npm install --omit=dev

FROM node:24-alpine
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -s /sbin/nologin -G roboshop
COPY --from=builder --chown=roboshop:roboshop /dist/ .
USER roboshop
EXPOSE 8080
CMD ["node", "server.js"]
