Effects allows to add predefined effects or custom effects to Bitmaps. It either modifies the original bitmap or generates a new one based on the method being called.  

**`grayscale(bitBeautyBitmap: BitBeautyBitmap)`**  
Converts the entire bitmap into greyscale bitmap.  

**`grayscale(bitBeautyBitmap: BitBeautyBitmap, applyRect: Rect)`**  
Converts a rectangular potion of the bitmap into greyscale. Rest remains as-is.  

**`sepia(bitBeautyBitmap: BitBeautyBitmap)`**  
Applies the sepia effect to the entire bitmap.  

**`sepia(bitBeautyBitmap: BitBeautyBitmap, applyRect: Rect)`**  
Applies the sepia effect to a defined section of the bitmap.  

**`invert(bitBeautyBitmap: BitBeautyBitmap)`**  
Inverts the color of the entire bitmap.  

**`invert(bitBeautyBitmap: BitBeautyBitmap, applyRect: Rect)`**  
Inverts the color of a certain section of the bitmap.  

**`polaroid(bitBeautyBitmap: BitBeautyBitmap)`**  
Applies the polaroid effect to the entire bitmap.  

**`polaroid(bitBeautyBitmap: BitBeautyBitmap, applyRect: Rect)`**  
Applies the polaroid effect to a defined section of the bitmap.  

**`blankAndWhite(bitBeautyBitmap: BitBeautyBitmap)`**  
Applies the black and white effect to the entire bitmap.  

**`blankAndWhite(bitBeautyBitmap: BitBeautyBitmap, applyRect: Rect)`**  
Applies the black and white effect to a defined section of the bitmap.  

**`applyCustomEffect(bitBeautyBitmap: BitBeautyBitmap, colorMatrix: ColorMatrix, applyRect: Rect)`**  
Applies a custom effect based on ColorMatrix to the bitmap.  