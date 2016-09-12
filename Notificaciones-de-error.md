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

Antes hay que configurar action Mailer
```ruby

  # Don't care if the mailer can't send.
  config.action_mailer.raise_delivery_errors = true
  config.action_mailer.perform_deliveries = true

  config.action_mailer.delivery_method = :smtp


  config.action_mailer.smtp_settings = {
    address:        'smtp.gmail.com',
    port:           587,
    domain:         'gmail.com',
    user_name:      'application@gmail.com',
    password:       '',
    authentication: 'plain',
    errornable_starttls_auto: true
  }

  config.action_mailer.default_url_options = { host: 'localhost:9096' }

```