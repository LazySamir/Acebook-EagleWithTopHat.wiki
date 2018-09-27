In the view for posts a time stamp was needed that corresponded to the post. Currently when a post is created the database creates a time stamp in the column for that post. 

The time is stored in the current format: 2018-09-25 20:08:03.852039

Not exactly a nice easy to read format. A method was placed in the Post class that converted this to a nice readable english version.

```
def convert_time
  created_at.strftime("%B %e, %Y at %I:%M %p")
end
```

The method when called in the view: 
```
post.convert_time
```

*created_at refers to a column that stores the time/date.