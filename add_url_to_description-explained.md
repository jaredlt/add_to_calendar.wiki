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

### Native URL field support

- Google: No
- Yahoo: No
- Office 365: No
- iCal / *.ics: Yes (although apparently not all clients support it - they just ignore it if they don't)

## What if I have set a description AND a URL

It will add the URL after the description, on a double new line.

```ruby
cal = AddToCalendar::URLs.new(
        start_datetime: Time.new(2020,12,12,13,30,00,0), 
        title: "Christmas party!", 
        timezone: 'Europe/London',
        url: "http://www.example.com",
        description: "Join us for food, drink and good times!"
      )
cal.google_url
#=> "https://www.google.com/calendar/render?action=TEMPLATE&text=Christmas%20party%21&dates=20201212T133000/20201212T143000&ctz=Europe/London&details=Join%20us%20for%20food%2C%20drink%20and%20good%20times%21%0A%0Ahttp%3A%2F%2Fwww.example.com"
```

![description-and-url](https://user-images.githubusercontent.com/8590311/81840906-8715ff00-9541-11ea-962f-a10e04459412.jpg)

## How can I stop the URL from automatically being added to the description?

Set `add_url_to_description: false` when creating the object:

```ruby
cal = AddToCalendar::URLs.new(
        start_datetime: Time.new(2020,12,12,13,30,00,0), 
        title: "Christmas party!", 
        timezone: 'Europe/London',
        url: "http://www.example.com",
        description: "Join us for food, drink and good times!",
        add_url_to_description: false
      )
```