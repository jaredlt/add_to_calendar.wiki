If you provide the `url` attribute when creating the AddToCalendar object, it will automatically add this URL into the description field.

```ruby
cal = AddToCalendar::URLs.new(
        start_datetime: Time.new(2020,12,12,13,30,00,0), 
        title: "Christmas party!", 
        timezone: 'Europe/London',
        url: "http://www.example.com"
      )
cal.google_url
#=> "https://www.google.com/calendar/render?action=TEMPLATE&text=Christmas%20party%21&dates=20201212T133000/20201212T143000&ctz=Europe/London&details=http%3A%2F%2Fwww.example.com"
```

![description-url](https://user-images.githubusercontent.com/8590311/81839331-4c12cc00-953f-11ea-9f28-ab4970be108b.jpg)

## Why?

Most of the providers do not natively support the URL field even though it is quite useful. iCal do support the `URL` field so it makes sense to have it as an available attribute. So for the providers which do not support it, the gem will automatically add it to the description.

## What if I have set a description and a URL

## How can I stop the URL from automatically being added to the description?