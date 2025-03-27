1. Describe the relationships between database tables (templates, campaigns, notifications, etc.)
2. What tasks are handled by Celery worker and how are they triggered?
3. What templating engine is used for notification content?
4. How are webhooks implemented (synchronous/async)? What error handling exists?
5. How does the service worker handle notification display with icon, image, badge?
6. >>>> What data validation is performed on incoming notification data?
7. >>>> What error handling and logging mechanisms exist for failures?
8. >>>> How is the system designed to handle large volumes?
9. >>>> How are webhooks secured? What authentication exists?
10. How are different timezones handled for scheduled notifications?
11. Is there a retry mechanism for failed deliveries or webhooks?