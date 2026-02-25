FROM python:3.13-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
  build-essential \
  python3-dev \
  libldap2-dev \
  libsasl2-dev \
  libssl-dev

COPY requirements.txt .

RUN pip install --upgrade pip
RUN pip3 install -r requirements.txt

COPY . .

VOLUME /data

EXPOSE 5000

CMD [ "python3", "./student_age.py" ]