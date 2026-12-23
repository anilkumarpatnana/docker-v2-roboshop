FROM python:3.14-alpine AS build
WORKDIR /dist
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/payment-v4.zip /tmp/
RUN apk add --no-cache unzip && unzip /tmp/payment-v4.zip -d . && pip install -r requirements.txt


FROM python:3.14-alpine
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -s /sbin/nologin -G roboshop
COPY --from=build /usr/local  /usr/local
COPY --from=build --chown=roboshop:roboshop /dist/  .
USER roboshop
EXPOSE 8080
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]
