This page describes how to update your Alhena deployment.

All versions are listed in Changelog (coming soon). The `latest` tag for each Docker image points to the most recent version.


## App


In `app`, update the version of the alhena-react image in `Dockerfile`

```
FROM shahcompbio/alhena-react:0.0.1 as builder

```

Rebuild the image

```
docker build . -t alhena
```

In `docker-compose.yml`, make sure the alhena-graphql image points to the same version:

```
    graphql:
      container_name: alhena-graphql
      image: shahcompbio/alhena-graphql:0.0.1
```

At this point, you should be able to restart your docker containers

```
docker-compose up -d
```

## Elasticsearch Loader

To update, just reinstall alhenaloader

```
pip install -e git://github.com/shahcompbio/alhenaloader.git#egg=alhenaloader
```

NOTE: For v1.0.4, please make sure you run the appropriate updater

```
pip install -e git://github.com/shahcompbio/alhenaloader.git@v1.0.4#egg=alhenaloader


alhenaloader update-to-v104
```