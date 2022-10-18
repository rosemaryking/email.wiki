Problem: GMAIL's color inversion in dark mode makes the text unreadable on a gradient background. In our case, we wanted to keep the text black.

Fix: Basically, by assigning a double inversion to the affected text, Gmail will invert the color & then invert it again.


1. In the header of the email, target Gmail with a special class:  

```
<style>
u + .body .gmail-blend-difference { background:#FFF; mix-blend-mode:difference; }
</style>
```

2. Where you need to retain the color, wrap the text in two divs:
```
<div class="gmail-blend-difference">
  <div class="gmail-blend-difference"> 
    Lorem Ipsum... 
  </div>
</div>
```

See [GIST](https://gist.github.com/rosemaryking/52023c3244301d13ea606c2ffc0b16b1) for example.  
See [Litmus](https://litmus.com/builder/AAnxqCN2tCXtPpN7) for renders.