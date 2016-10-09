The instructions below assume you have PostgreSQL up and running. There are many good guides on the Internet about that, this is [one](https://cloud.google.com/solutions/set-up-postgres) of them.

To import the annotations into PostgreSQL, connect to the Postgres server with psql and run the following commands:

**Note:** this is a work in progress, and it's known to be incomplete and suboptimal. Suggestions to improve it are very welcome!

```
postgres=# CREATE DATABASE openimages;
CREATE DATABASE
postgres=# \c openimages
You are now connected to database "openimages" as user "username".
postgres=# CREATE TABLE Images (
  ImageID CHAR(16),
  Subset VARCHAR,
  OriginalURL VARCHAR,
  OriginalLandingURL VARCHAR,
  License VARCHAR,
  AuthorProfileURL VARCHAR,
  Author VARCHAR,
  Title VARCHAR,
  OriginalSize BIGINT,
  OriginalMD5 VARCHAR,
  PRIMARY KEY(ImageID)
);
CREATE TABLE
postgres=# CREATE TABLE Labels (
  ImageID CHAR(16) REFERENCES Images(ImageID),
  Source VARCHAR,
  LabelName VARCHAR,
  Confidence REAL,
  PRIMARY KEY(ImageID, Source, LabelName)
);

```

Now, let's load the data from the CSV files:

```
postgres=# \COPY Images FROM 'images_2016_08/validation/images.csv' DELIMITER ',' CSV HEADER
COPY 167056
postgres=# \COPY Images FROM 'images_2016_08/train/images.csv' DELIMITER ',' CSV HEADER;
COPY 9011219
postgres=# \COPY Labels FROM 'human_ann_2016_08/validation/labels.csv' DELIMITER ',' CSV HEADER;
COPY 1741384
postgres=# \COPY Labels FROM 'machine_ann_2016_08/validation/labels.csv' DELIMITER ',' CSV HEADER;
COPY 2060220
postgres=# \COPY Labels FROM 'machine_ann_2016_08/train/labels.csv' DELIMITER ',' CSV HEADER;
COPY <????>
```

You can now verify that import was successful:

```
postgres=# SELECT Subset, count(*) FROM Images GROUP BY Subset;
   subset   |  count  
------------+---------
 train      | 9011219
 validation |  167056
(2 rows)
```

TODO: add more query samples.

TODO: import dict.csv