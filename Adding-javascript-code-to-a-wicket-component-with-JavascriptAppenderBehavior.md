In several situations when you develop with wicket you need to integrate some javascript code. Here comes the [JavascriptAppenderBehavior](https://github.com/astrapi69/jaulp-wicket/blob/master/jaulp-wicket-behaviors/src/main/java/de/alpharogroup/wicket/behaviors/JavascriptAppenderBehavior.java) in play.

# How to use it

If you want to add this behavior to your page you can to this with the following examle:

```
add(JavascriptAppenderBehavior.builder().id("xy").javascript("alert('foo bar');").build());
```

this will add the given javascript code with the id 'xy' to your page and show a javascript alert dialog with content 'foo bar'.

