```
#ifndef MYOUTPUT_H
#define MYOUTPUT_H
#include <sstream>
using namespace std;
// used from TextOutputDev
void MyOutput  (void *stream, const char *text, int len){
    int i =0;
    while (i < len){
        ((std::ostringstream * )stream)->put(text[i]);
        i++;
    }
}
#endif // MYOUTPUT_H
```

```
#ifndef PDFREADER_H
#define PDFREADER_H
#include "goo/gtypes.h"
#include <QString>

class PdfReader{
    const double resolution = 72.0;
    const GBool physLayout =gFalse;
    const double fixedPitch = 0;
    const GBool rawOrder = gFalse;

public:
    PdfReader();
    QString convert(QString absoluteFileName,int firstPage=0  ,int lastPage=0);
};

#endif // PDFREADER_H
```


```
#include "pdfreader.h"
#include <QDebug>
#include <sstream>
// poppler stuff
#include "goo/GooString.h"
#include "GlobalParams.h"
#include "PDFDoc.h"
#include "PDFDocFactory.h"
#include "TextOutputDev.h"

#include <myoutput.h>

// not 100 % thread safe
PdfReader::PdfReader() {
}

/**
 * @brief PdfReader::convert
 * @param absoluteFileName
 * @param firstPage
 * @param lastPage
 * @return plain text of the pdf
 */
QString PdfReader::convert(QString absoluteFileName,int firstPage  ,int lastPage) {
    QString outputString;

    // or global for the lib, init in constructor of a class
    // just init to avoid null ptr access
    if(!globalParams){
        globalParams = new GlobalParams();
    }
    GooString *ownerPW = NULL;
    GooString *userPW = NULL;
    GooString *fileName = new GooString(absoluteFileName.toStdString().c_str());


    std::ostringstream *stream = new std::ostringstream();

    // open PDF file
    PDFDoc *doc = PDFDocFactory().createPDFDoc(*fileName, ownerPW, userPW);
    TextOutputDev * textOut = new TextOutputDev(MyOutput, stream,physLayout, fixedPitch, rawOrder );

    if (textOut->isOk()) {
        for (int page = firstPage; page <= lastPage; ++page) {
            doc->displayPages(textOut, firstPage, lastPage, resolution, resolution, 0,
                              gTrue, gFalse, gFalse);
        }
    }

    outputString = QString::fromStdString(stream->str());

    // clean up
    delete stream;
    delete textOut;
    delete doc;
    delete globalParams;

    return outputString;
}

```

