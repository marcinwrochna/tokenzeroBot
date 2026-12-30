Test with `npx serve --cors -p 8000`
and to your `https://en.wikipedia.org/wiki/User:Tokenzero/common.js` add:
```
mw.loader.load('http://localhost:8000/infoboxJournal.js');
```
