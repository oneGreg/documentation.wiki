```
#ifndef OrderObject_H
#define OrderObject_H
#include "qmetaobject.h"
#include "qobject.h"
#include "qvariant.h"
class OrderObject : public QObject {
    Q_OBJECT
    Q_PROPERTY(Order order MEMBER m_order)
public:

    // Fields
    enum class Order {
        Red=0, Blue, Green,Black,White
    };
    Q_ENUM(Order)
    //
    Q_INVOKABLE QString getName(const OrderObject::Order &enumValue)
    {
        return QVariant::fromValue(enumValue).toString();
    }

    Q_INVOKABLE QString fieldName(const Order &enumValue)
    {
        QMetaObject metaObject = OrderObject::staticMetaObject;
        QMetaEnum metaEnum = metaObject.enumerator(metaObject.indexOfEnumerator("Order"));
        QString text =  QString(metaEnum.valueToKey((int)enumValue));
        // initLower
        QString f = text.left(1).toLower();
        return f + text.right(text.length() -1) ;
    }
    //
    Order getPkEnum(){
        return Order::Red;
    }
    //
    QString  getPkFieldName(){
        return fieldName(Order::Red);
    }


private:
    Order m_order;
};


#endif // OrderObject_H


```

```
    qmlRegisterType<OrderObject>(    // C++ datatype
        "com.kdab.components",         // import statement
        42, 0,                         // major and minor version of the import
        "OrderThing");                 // name in QML
```