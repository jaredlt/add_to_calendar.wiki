Eg.

```
Come join us for fun, cake, drinks and good times!

PS. Smart casual
No gifts please
```

Multi-line descriptions are created by passing a newline control character `\n` into the `description` String.

- NB. Outlook.com and Office365 do not seem to work this way. If you know of a way to get this working please create an issue and let me know!

```ruby
cal = AddToCalendar::URLs.new(
        start_datetime: Time.new(2020,12,12,13,30,00,0), 
        title: "Christmas party!", 
        timezone: 'Europe/London',
        description: "Come join us for fun, cake, drinks and good times!\n\nPS. Smart casual\nNo gifts please"
      )
cal.google_url
#=> "https://www.google.com/calendar/render?action=TEMPLATE&text=Christmas%20party%21&dates=20201212T133000/20201212T143000&ctz=Europe/London&details=Come%20join%20us%20for%20fun%2C%20cake%2C%20drinks%20and%20good%20times%21%0A%0APS.%20Smart%20casual%0ANo%20gifts%20please"
```

![multiline-description](https://user-images.githubusercontent.com/8590311/82119091-05cba000-97bf-11ea-843a-a9a0101ecd21.jpg)