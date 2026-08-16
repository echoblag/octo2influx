FROM dhi.io/python:3.14-debian AS builder

LABEL maintainer="Blag Ivanov <88674890+echoblag@users.noreply.github.com>"

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

WORKDIR /usr/src/app

#RUN useradd -u 9923 octo2influx --create-home

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY octo2influx.py ./
COPY loop.sh ./

FROM dhi.io/python:3.14-debian

WORKDIR /usr/src/app

COPY --from=builder /usr/src/app /usr/src/app

#RUN chown 9923:9923 /usr/src/app/*

#USER octo2influx

USER 65532

ENV FREQ=1h

ENTRYPOINT [ "bash", "loop.sh" ]
