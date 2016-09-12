```ruby
gem 'exception_notification'
```

Se agrega en el evirontment production
```ruby
  config.middleware.use ExceptionNotification::Rack,
  :email => {
    :email_prefix => "[Error Middle office - AEROLAPLATA] ",
    :sender_address => %{"notifier" <notifier@example.com>},
    :exception_recipients => %w{pepe@gmail.com }
  }
```