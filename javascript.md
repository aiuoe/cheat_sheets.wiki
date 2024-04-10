**download file:**
```
const blob = new Blob(responseCsv.dataCsv, { type: 'text/csv; charset=utf-8' });
const url = window.URL.createObjectURL(blob);
window.open(url);
```