FROM mongo:5.0.12

WORKDIR /seed
COPY fixture.json /seed/fixture.json

CMD ["sh", "-c", "mongoimport --host db --port 27017 --db mydb --collection mycollection --jsonArray --file /seed/fixture.json && echo 'Seeded mydb.mycollection'"]
