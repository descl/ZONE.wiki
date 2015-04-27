Lancer sur 2 terminaux:
virtualenv /www/sentry/
source /www/sentry/bin/activate

sentry --config=/etc/sentry.conf.py  celery worker -B
et 
sentry --config=/etc/sentry.conf.py  start
