# Crear propio Log en rails en un archivo diferente.


_lib/hotel_logger.rb_

```ruby
class HotelLogger < Logger
  def format_message(severity, timestamp, progname, msg)
    "#{msg}\n"
  end
end
HOTEL_LOGGER = HotelLogger.new("#{Rails.root}/log/hotel_detail_id.log")
```

_Agregar en el modelo que se quiera usar:_
```ruby
require "hotel_logger"
```

_Llamar con : _
```ruby
API_V2_LOGGER.info content.to_json
```
