## Exception:

license is expired, following exception happens:
```
login is disabled because your license has expired. please extend your license or disable security in elasticsearch.
```

## How to solve:

- add following line in *elasticsearch.yml* for elasticsearch
```
xpack.security.enabled: false
```
- restart elasticseach.

## refer:
- https://www.elastic.co/guide/en/x-pack/current/installing-xpack.html