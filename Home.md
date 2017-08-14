**Double Tap View** is an Android library to create an animation when double tap a custom view.

It's fully customizable and really easy to use.

I'm open to suggestions and bug reports to try to improve it.

# Add to your project

You just need to add the Maven Jitpack repository on Project Gradle:
```xml
 allprojects {
    repositories {
      maven { url 'https://jitpack.io' }
    }
 }
```

and de library dependence on Module Gradle:

```xml
 dependencies {
    compile 'com.github.douglasspgyn:DoubleTapView:0.4.0'
 }
```

Sync your project and it's done!

# Double Tap View Elements

These are some Double Tap View elements and names.

![Double Tap View](http://i.imgur.com/lIiXhze.png)

# Layout (XML)

This is an example of a Double Tap View with all custom attributes:

```xml
<douglasspgyn.com.github.doubletapview.DoubleTapView
        android:id="@+id/doubleTapView"
        android:layout_width="200dp"
        android:layout_height="200dp"
        android:background="#CCC"
        app:animatedViewAnimation="@anim/bounce_in_out"
        app:animatedViewBackground="@drawable/background_view"
        app:animatedViewBackgroundColor="@color/colorAccent"
        app:animatedViewDrawable="@drawable/ic_android"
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
app:animatedViewBackground="@drawable/background_view"
```

### Animated View Background Color

The color of the Animated View Background.

```xml
app:animatedViewBackgroundColor="@color/colorAccent"
```

### Animated View Drawable

The drawable displayed on the top of all.

```xml
app:animatedViewDrawable="@drawable/ic_android"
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
doubleTapView.setAnimatedViewBackground(R.drawable.background_view);
doubleTapView.setAnimatedViewBackgroundColor(R.color.colorAccent);
doubleTapView.setAnimatedViewDrawable(R.drawable.ic_android);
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
doubleTapView.setAnimatedViewBackground(R.drawable.background_view);
doubleTapView.setAnimatedViewDrawable(getResources().getDrawable(R.drawable.background_view));
doubleTapView.setAnimatedViewDrawable(ContextCompat.getDrawable(this, R.drawable.background_view));
```

### Animated View Background Color

The color of the Animated View Background.

```java
doubleTapView.setAnimatedViewBackgroundColor("#FF4081");
doubleTapView.setAnimatedViewBackgroundColor(R.color.colorAccent);
```

### Animated View Drawable

The drawable displayed on the top of all.

```java
doubleTapView.setAnimatedViewDrawable(R.drawable.ic_android);
doubleTapView.setAnimatedViewDrawable(getResources().getDrawable(R.drawable.ic_android));
doubleTapView.setAnimatedViewDrawable(ContextCompat.getDrawable(this, R.drawable.ic_android));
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
It's fully compatible with other librarys like Picasso.

```java
Picasso.with(this).load("http://i.imgur.com/DvpvklR.png").into(doubleTapView.getBackgroundImageView());
```
###### Double Tap View is based on a Relative Layout so you need to use _doubleTapView.getBackgroundImageView()_ to set the background image and not directly.