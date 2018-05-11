The data-driven development likes the test-driven development 

Test-driven development means we would design the interface for tester and design the testing case, after that the developer implement the interface. The same is true for developing that we would design the product's data first.

General speaking, data and driven mode are the two parts of data-driven development, in this section, I'd like to talk about the driven mode that base on the virtual logic class (data).

In traditional gaming programming, the workflow is:

Analyzing the business -> designing dynamic business struct -> designing static configuration struct by developer -> coding (loading configuration file and implement the needs) -> release version

In NoahGameFrame, the workflow is:

Analyzing the business (using excel generate the configuration/data struct automatically) -> designing business interface -> coding (just implement the needs) -> release version

We can clear to know from the workflow that it can generate the configuration/data struct automatically when the developer analyzing the business with the designer, it's the way to design the logic class.

After we have the logic class struct, then we can add an observer for these classes, below are the examples:


```C++
class NFIProperty
{
    int64 GetInt();
    float GetFloat();
    string GetString();
    GUID GetObject();

    void SetInt(Int64 value);
    void SetFloat(float value);
    void SetString(string value);
    void SetObject(GUIDvalue);

    //adding a call back handler (observer)
    void RegisterCallback(PROPERTY_EVENT_FUNCTOR_PTR cb);

    //call all handler point when event happended
    int OnEventHandler(NFIDataList::TData oldVar, NFIDataList::TData newVar);

    //the handler list
    vector<PROPERTY_EVENT_FUNCTOR_PTR> mtPropertyCallback;
};
```

First of all, we would register a handler into the property:

```
void NFCProperty::RegisterCallback(const PROPERTY_EVENT_FUNCTOR_PTR& cb)
{
    mtPropertyCallback.push_back(cb);
}
```

Then we change the value of this property, it will trigger the event handler automatically.

```
bool NFCProperty::SetInt(const NFINT64 value)
{
    if (eType != TDATA_INT)
    {
        return false;
    }

    if (value == GetInt())
    {
        return false;
    }

    NFCDataList::TData oldValue;
    oldValue = GetInt();

    mxData->SetInt(value);

    //trigger
    OnEventHandler(oldValue, value);

    return true;
}
```

Finnally the trigger working:

```
int NFCProperty::OnEventHandler(const NFIDataList::TData& oldVar, const NFIDataList::TData& newVar)
{
    if (mtPropertyCallback.size() <= 0)
    {
        return 0;
    }

    TPROPERTYCALLBACKEX::iterator it = mtPropertyCallback.begin();
    TPROPERTYCALLBACKEX::iterator end = mtPropertyCallback.end();
    for (it; it != end; ++it)
    {
        
        PROPERTY_EVENT_FUNCTOR_PTR& pFunPtr = *it;
        PROPERTY_EVENT_FUNCTOR* pFunc = pFunPtr.get();

        pFunc->operator()(mSelf, msPropertyName, oldVar, newVar);
    }

    return 0;
}
```

Yes, it's an observer pattern!

The class NFDataList::TData it is the same mean as the object of java/c#.

By now we can know that when we change the data then the observer will call the callback function which we register! So we can monitor the value of the props and add logic function. For example, we want to add some items for some players when the level is changed, we just need to register a function as the callback function of the property named "Level", then we can add items for that players. it's easy to divide a big function into several small functions to reduce the coupling.

The workflow of data-driven as below:
![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/NF_Event_driver.png)


