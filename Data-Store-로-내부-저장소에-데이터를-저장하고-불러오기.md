## Shared Preferences 대신 DataStore
![image](https://github.com/user-attachments/assets/d617ce04-bc9a-4ed9-85db-3893710ea8a3)

공식 문서에서 `SharedPreferences` 대신 `DataStore` 을 권장하여 사용함.

## DataStore
- **`Preference DataStore`**
- **`Proto DataStore`**

두 가지가 있는데 여기선 **`Preference DataStore`** 을 사용한다.

## DataStore 사용법
- [Preferences Datastore 만들기](https://developer.android.com/topic/libraries/architecture/datastore?gclid=CjwKCAjwj42UBhAAEiwACIhADmSJb4KDz1M31oT2B5_TdS5hNZnB8MtfVVPXF9rx4Q7EGTfSi_etKhoCzY8QAvD_BwE&gclsrc=aw.ds&hl=ko#preferences-create)

### 선언

```kotlin
// 아무데나 선언해도 됨.
private val Context.dataStore by preferencesDataStore(name = "dataStore")
```
본 프로젝트에서는 `DataStoreManager.kt` 안에 위치함.

### 사용
**저장/업데이트**
```kotlin
private val intDataKey = intPrefrencesKey("intData")

suspend fun updateData(data : Int, context : Context) {
    context.dataStore.edit { preferences ->
        preferences[intDataKey] = data
    }
}
```
**읽기**

```kotlin
private val intDataKey = intPreferencesKey("intData") // 쓴 키와 동일해야 함.

suspend fun getData(context : Context): Flow<Int> =
    context.dataStore.data
        .catch { exception ->
            if (exception is IOException) { emit(emptyPreferences()) } // IOException 이 발생하면 empty 를 보냄
            else { throw exception } // 그 외 예외면 그 예외를 던짐
        }
        .map { preferences ->
            preferences[themeKey] ?: 0 // 처음엔 비어있기 때문에 default 값 리턴
        }


```

**ViewModel 에서 저장**

```kotlin
private fun saveData() {
    val intData = 10
    viewModelScope.launch {
        dataStoreManager.updateData(intData, context)
    }
}
```

**ViewModel 에서 읽기**
```kotlin
private val _intData = MutableStateFlow(0)
val intData : StateFlow<Int> = _intData

private fun loadData() {
    viewModelScope.launch {
        dataStoreManger.getData(context).collect { intData ->
            _intData.value = intData
        }
    }    
}
```

### Reference
[Android Developers - DataStore](https://developer.android.com/topic/libraries/architecture/datastore?gclid=CjwKCAjwj42UBhAAEiwACIhADmSJb4KDz1M31oT2B5_TdS5hNZnB8MtfVVPXF9rx4Q7EGTfSi_etKhoCzY8QAvD_BwE&gclsrc=aw.ds&hl=ko#proto-write)


[Android Developers - Preferences DataStore Codelab](https://developer.android.com/codelabs/basic-android-kotlin-training-preferences-datastore?hl=ko#0)