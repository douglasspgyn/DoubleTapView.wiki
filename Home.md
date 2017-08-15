**Double Tap View** is an Android library to create an animation when double tap a custom view.

A customizable view with a cool animation when double tap it and a simple listener.

I'm open to suggestions and bug reports to try to improve it.

![](http://i.imgur.com/7reSNWr.gif) 

# Add to your project

You just need to add the Maven Jitpack repository on Project Gradle:
```xml
 allprojects {
    repositories {
      maven { url 'https://jitpack.io' }
    }
 }
```

and the library dependence on Module Gradle:

```xml
 dependencies {
    compile 'com.github.douglasspgyn:DoubleTapView:0.6.0'
 }
```

Sync your project and it's done!

# Elements

These are some Double Tap View elements and names.

![Double Tap View](http://i.imgur.com/lIiXhze.png)

# Layout (XML)

This is an example of a Double Tap View with all custom attributes:

```xml
<douglasspgyn.com.github.doubletapview.DoubleTapView
        android:id="@+id/doubleTapView"
        android:layout_width="200dp"
        android:layout_height="200dp"
        app:animatedViewAnimation="@anim/bounce_in_out"
        app:animatedViewBackground="@drawable/round_background_view"
        app:animatedViewBackgroundColor="@color/colorPrimary"
        app:animatedViewDrawable="@drawable/ic_android"
        app:animatedViewDrawableColor="@color/colorAccent"
        app:animatedViewMeasure="100dp"
        app:backgroundScaleType="centerInside" />
```

### Animation

You can choose what animation will be displayed directly from xml.
```xml
app:animatedViewAnimation="@anim/bounce_in_out"
```

### Animated View Background

That's a drawable used as background of the animated view.

```xml
app:animatedViewBackground="@drawable/round_background_view"
```

You can use any drawable but in the library is included _round_background_view_ (default), _square_background_view_ and _heart_background_view_.

### Animated View Background Color

The color of the Animated View Background.

```xml
app:animatedViewBackgroundColor="@color/colorPrimary"
```

### Animated View Drawable

The drawable displayed on the top of all.

```xml
app:animatedViewDrawable="@drawable/ic_android"
```

### Animated View Drawable Color

The color of the drawable displayed on the top of all.

```xml
app:animatedViewDrawableColor="@color/colorAccent"
```

### Animated View Measure

The measure of the height and width.

```xml
app:animatedViewMeasure="100dp"
```


### Background Scale Type

Used to define what is the scale type of the Background Image View.

```xml
app:backgroundScaleType="centerInside"
```

# Code

A simple example with some Double Tap View custom attributes programmatically:

```java
doubleTapView.setAnimatedViewAnimation(R.anim.bounce_in_out);
doubleTapView.setAnimatedViewBackground(R.drawable.round_background_view);
doubleTapView.setAnimatedViewBackgroundColor(R.color.colorPrimary);
doubleTapView.setAnimatedViewDrawable(R.drawable.ic_android);
doubleTapView.setAnimatedViewDrawableColor(R.color.colorAccent);
doubleTapView.setAnimatedViewMeasure(100);
```

### Animation

You can choose what animation will be displayed programatically.
```java
doubleTapView.setAnimatedViewAnimation(R.anim.bounce_in_out);
```

### Animated View Background

That's a drawable used as background of the animated view.

```java
doubleTapView.setAnimatedViewBackground(R.drawable.round_background_view);
doubleTapView.setAnimatedViewDrawable(getResources().getDrawable(R.drawable.round_background_view));
doubleTapView.setAnimatedViewDrawable(ContextCompat.getDrawable(this, R.drawable.round_background_view));
```
You can use any drawable but in the library is included _round_background_view_ (default), _square_background_view_ and _heart_background_view_.

### Animated View Background Color

The color of the Animated View Background.

```java
doubleTapView.setAnimatedViewBackgroundColor("#3F51B5");
doubleTapView.setAnimatedViewBackgroundColor(R.color.colorPrimary);
```

### Animated View Drawable

The drawable displayed on the top of all.

```java
doubleTapView.setAnimatedViewDrawable(R.drawable.ic_android);
doubleTapView.setAnimatedViewDrawable(getResources().getDrawable(R.drawable.ic_android));
doubleTapView.setAnimatedViewDrawable(ContextCompat.getDrawable(this, R.drawable.ic_android));
```

### Animated View DrawableColor

The color of the Animated View Drawable.

```java
doubleTapView.setAnimatedViewBackgroundColor("#FF4081");
doubleTapView.setAnimatedViewBackgroundColor(R.color.colorAccent);
```

### Animated View Measure

The measure of the height and width.

```xml
doubleTapView.setAnimatedViewMeasure(100);
```


### Enable/Disable Double Tap

You can enable, disable and check the state.

```java
doubleTapView.enableDoubleTap();
doubleTapView.disableDoubleTap();
doubleTapView.isDoubleTapEnabled();
```

### Listener

You can attach a listener, remove or get it.

```java
doubleTapView.setOnDoubleTapEventListener(new DoubleTapView.onDoubleTapEventListener() {
            @Override
            public void onDoubleTap() {
                Toast.makeText(context, "Double Tap Callback", Toast.LENGTH_SHORT).show();
            }
        });
        
doubleTapView.removeOnDoubleTapEventListener();
doubleTapView.getDoubleTapEventListener();
```

### Background Image View

That's the image on the back of all.

```java
doubleTapView.getBackgroundImageView()
```

It's fully compatible with other librarys like Picasso.

```java
Picasso.with(this).load("http://i.imgur.com/DvpvklR.png").into(doubleTapView.getBackgroundImageView());
```
###### Double Tap View is based on a Relative Layout so you need to use _doubleTapView.getBackgroundImageView()_ to set the background image and not directly.