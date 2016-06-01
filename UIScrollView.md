### Vertical scroll only scrollview

https://www.youtube.com/watch?v=rjTS9fyWqdg

---

### Proper way to setup UIScrollView to avoid constraint frustations

(1) UIView
   --> (2) UIScrollView
          --> (3) UIView (A view which holds all content)

Pin (2) to leading, trailing, bottom, and top of (1).
Pin (3) to leading, trailing, bottom and top of (2).
Magic constraint: Pin (3) equal width (if you want vertical scrolling, else equal height) to (1)

Credits: https://github.com/bes