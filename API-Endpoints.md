
## Auth 
- `/auth/login` [POST] - Login
- `/auth/register` [POST] - Register
- `/auth/reset-password/send-code` [POST] - Send reset password email
- `/auth/reset-password/confirm` [POST] - Confirm reset password

## Users
- `/me` [GET] - Get my profile

## Habits
- `/habits` [POST] - Create a new habit
- `/habits?date=2023-01-01` [GET] - List my habits for a certain date
- `/habits/<uuid>/records` [POST] - Submit a record for a habit
