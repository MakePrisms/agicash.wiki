We download the fonts and then use Remix to preload them.

1. Download a font (ie. from fonts.google.com)
2. Unzip the font

```bash
unzip font.zip
```

3. Convert to woff2

```bash
bunx ttf2woff2 < YourFont-VariableFont_wght.ttf > YourFont-VF.woff2
```

> NOTE: the above unzipping and conversion works for fonts from Google fonts. Have not tested other font sources. Replace `YourFont` with your font name.

4. Move the .woff2 font file to `public/fonts`

5. Define the font face in `app/fonts.css`

```css
@font-face {
    font-family: 'Your Font';
    src: url('/fonts/YourFont.woff2') format('woff2-variations');
    font-display: swap; /* prevents flash of invisible text */
    font-style: normal;
  }
```

6. Preload the font in the `app/root.tsx` `LinksFunction`. Add this to the links function:

```js
 {
    rel: 'preload',
    href: '/fonts/YourFont.woff2',
    as: 'font',
    type: 'font/woff2',
    crossOrigin: 'anonymous',
  }
```

7. Finally, add the font to `tailwind.config.ts`

```js
 fontFamily: {
   'your-font': ['Your Font', 'sans-serif'],
 },
```

