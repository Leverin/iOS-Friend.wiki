    - (void)drawRect:(CGRect)rect
    {
       CGContextRef ref = UIGraphicsGetCurrentContext();

      /* We can only draw inside our view, so we need to inset the actual 'rounded content' */
      CGRect contentRect = CGRectInset(rect, _shadowRadius, _shadowRadius);
    
      /* Create the rounded path and fill it */
      UIBezierPath *roundedPath = [UIBezierPath bezierPathWithRoundedRect:contentRect cornerRadius:_cornerRadius];
      CGContextSetFillColorWithColor(ref, _fillColor.CGColor);
      CGContextSetShadowWithColor(ref, CGSizeMake(0.0, 0.0), _shadowRadius, _shadowColor.CGColor);
      [roundedPath fill];

      /* Draw a subtle white line at the top of the view */
      [roundedPath addClip];
      CGContextSetStrokeColorWithColor(ref, [UIColor colorWithWhite:1.0 alpha:0.6].CGColor);
      CGContextSetBlendMode(ref, kCGBlendModeOverlay);

      CGContextMoveToPoint(ref, CGRectGetMinX(contentRect), CGRectGetMinY(contentRect)+0.5);
      CGContextAddLineToPoint(ref, CGRectGetMaxX(contentRect),   CGRectGetMinY(contentRect)+0.5);
      CGContextStrokePath(ref);
     }

http://stackoverflow.com/a/25423320/2919327