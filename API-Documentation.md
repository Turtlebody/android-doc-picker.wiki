Declare and Initialize MediaPicker.

#### Java
```java
ArrayList<String> docs = new ArrayList<>();
docs.add(DocConstants.DocTypes.PDF);
docs.add(DocConstants.DocTypes.MS_POWERPOINT);
docs.add(DocConstants.DocTypes.MS_EXCEL);
docs.add(DocConstants.DocTypes.TEXT);


DocPickerConfig pickerConfig = new DocPickerConfig()
        .setAllowMultiImages(false)
        .setShowConfirmationDialog(true)
        .setExtArgs(docs);

DocPicker.with(this)
        .setConfig(pickerConfig)
        .onResult()
        .subscribe(new Observer<ArrayList<Uri>>() {
            @Override
            public void onSubscribe(Disposable d) { }

            @Override
            public void onNext(ArrayList<Uri> uris) {
                //uris: list of uri
            }

            @Override
            public void onError(Throwable e) { }

            @Override
            public void onComplete() { }
        });
```

#### Kotlin
```kotlin
val docs = arrayListOf<String>(
    DocConstants.DocTypes.PDF,
    DocConstants.DocTypes.MS_WORD,
    DocConstants.DocTypes.MS_POWERPOINT,
    DocConstants.DocTypes.MS_EXCEL,
    DocConstants.DocTypes.TEXT)

val pickerConfig = DocPickerConfig()
    .setShowConfirmationDialog(true)
    .setAllowMultiSelection(false)
    .setExtArgs(docs)

DocPicker.with(this)
    .setConfig(pickerConfig)
    .onResult()
    .subscribe({
        println ( "here is the list: $it" )
    },{
        println ( "error: ${it.printStackTrace()}")
    })
```

## Explanation:

#### 1. DocPickerConfig:
It is use to set the configuration.
1. **.setAllowMultiSelection(booleanValue)**: tells whether to select single file or multiple file.
2. **.setShowConfirmationDialog(booleanValue)**: tells whether to show confirmation dialog on selecting the file(only work in single file selection).
3. **.setExtArgs(stringArrayValue)**: this will help in filtering the docs base on this speficied extentions(values in stringArray).

eg.
```java
//Pick single file with confirmation dialog and set extentions arguments
ArrayList<String> docs = new ArrayList<String>();
docs.add(DocConstants.DocTypes.PDF);
docs.add(DocConstants.DocTypes.MS_POWERPOINT);
docs.add(DocConstants.DocTypes.MS_EXCEL);
docs.add(DocConstants.DocTypes.TEXT);


DocPickerConfig pickerConfig = new DocPickerConfig()
        .setAllowMultiSelection(false)
        .setShowConfirmationDialog(true)
        .setExtArgs(docs);
```