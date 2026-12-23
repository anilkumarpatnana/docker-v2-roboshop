FROM alpine:3.20 AS builder
WORKDIR /dist
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/frontend-v4.zip  /tmp/
RUN  apk add --no-cache unzip && unzip /tmp/frontend-v4.zip -d .


FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY --from=builder /dist/ /usr/share/nginx/html/
COPY roboshop.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
