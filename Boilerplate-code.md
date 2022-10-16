### ViewModelFactory
```kotlin
class InventoryViewModel(private val itemDao: ItemDao) : ViewModel() {
...

    class InventoryViewModelFactory(private val dao: ItemDao): ViewModelProvider.Factory {
        override fun <T : ViewModel?> create(modelClass: Class<T>): T {
            if (modelClass.isAssignableFrom(InventoryViewModel::class.java)) {
                @Suppress("UNCHECKED_CAST")
                return InventoryViewModel(dao) as T
            }
            throw IllegalArgumentException("Unknown ViewModel class")
        }
    }
}
```

### ViewModel instance inside Fragment
```kotlin
private val viewModel: InventoryViewModel by activityViewModels {
   InventoryViewModelFactory(
       (activity?.application as InventoryApplication).database
           .itemDao()
   )
}
```