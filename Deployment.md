## Deployment Services 

### Deployment order:
At the moment, the order doesn't affect dependencies between services.

#### Processing service: [/processing](https://github.com/Kaitrenfsw/processing)
Ports:
- internal: 8000
- external:8000

Build and deploy:
```
docker-compose up --build
```
Just deploy:
```
docker-compose up
```
##### After build and deploy:
Run migrations:
```
docker-compose exec processing python service_TM/manage.py migrate
```
Run fixture:
```
docker-compose exec processing python service_TM/manage.py loaddata service_TM/fixture.json
```

#### Business-rules service: [/business_rules](https://github.com/Kaitrenfsw/business_rules)
Ports:
- internal: 8001
- external:8001

Build and deploy:
```
docker-compose up --build
```
Just deploy:
```
docker-compose up
```
##### After build and deploy:
Run migrations:
```
docker-compose exec business-rules python manage.py migrate
```
Run fixture:
```
docker-compose exec business-rules python manage.py loaddata service_TM/fixture.json
```
#### PreProcessing: [/rssextractor](https://github.com/Kaitrenfsw/rssextractor) and RSSextractor: [/preprocessing](https://github.com/Kaitrenfsw/preprocessing)

Build and deploy:
```
docker-compose up --build
```
Just deploy:
```
docker-compose up
```

#### BFF:[/bff](https://github.com/Kaitrenfsw/bff)
Ports:
- internal: 4000
- external: 4000

Install dependencies:
```
docker-compose run bff mix deps.get
```
Build and deploy:
```
docker-compose up --build
```
Just deploy:
```
docker-compose up
```


