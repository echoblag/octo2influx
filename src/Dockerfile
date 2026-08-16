FROM python:3.14.7-trixie AS builder

LABEL maintainer="Blag Ivanov <88674890+echoblag@users.noreply.github.com>"

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

WORKDIR /usr/src/app

RUN useradd -u 9923 octo2influx --create-home
RUN chown 9923:9923 /usr/src/app/*
USER octo2influx

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY octo2influx.py ./
COPY loop.sh ./

FROM python:3.14.7-trixie

WORKDIR /usr/src/app

RUN useradd -u 9923 octo2influx --create-home
USER octo2influx

COPY --from=builder /usr/src/app /usr/src/app

USER octo2influx

ENV FREQ=1h

ENTRYPOINT [ "bash", "loop.sh" ]
