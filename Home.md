# 🌌 MVVM Architecture with Jetpack Compose & StateFlow

A comprehensive guide to implementing clean MVVM architecture in Android with Jetpack Compose and StateFlow for reactive UI updates.

## 📋 Table of Contents
- [[Architecture Overview](https://github.com/hamzariffic/MVVM/wiki/_new#architecture-overview)](#architecture-overview)
- [[Core Components](https://github.com/hamzariffic/MVVM/wiki/_new#core-components)](#core-components)
- [[StateFlow Implementation](https://github.com/hamzariffic/MVVM/wiki/_new#stateflow-implementation)](#stateflow-implementation)
- [[Code Examples](https://github.com/hamzariffic/MVVM/wiki/_new#code-examples)](#code-examples)
- [[Best Practices](https://github.com/hamzariffic/MVVM/wiki/_new#best-practices)](#best-practices)
- [[Testing](https://github.com/hamzariffic/MVVM/wiki/_new#testing)](#testing)

## Architecture Overview

```mermaid
graph TD
    subgraph "Presentation Layer"
        A[View/Compose] -->|Observes| B[ViewModel]
        B -->|Updates| A
    end
    subgraph "Domain Layer"
        B -->|Uses| C[Use Cases]
        C -->|Business Logic| B
    end
    subgraph "Data Layer"
        C -->|Repository Interface| D[Repository]
        D --> E[Remote API]
        D --> F[Local Database]
        D --> G[Cache/Preferences]
    end
    style B fill:#4b0082,color:white
    style C fill:#2e8b57,color:white
    style D fill:#ff6347,color:white
```

## Core Components

### 1. View Layer (Jetpack Compose)

**Responsibilities:**
- UI rendering and user interactions
- Observing ViewModel state
- Zero business logic

```kotlin
@Composable
fun UserProfileScreen(
    viewModel: UserProfileViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    
    LaunchedEffect(Unit) {
        viewModel.loadUserProfile()
    }
    
    when (uiState) {
        is UserProfileUiState.Loading -> {
            LoadingIndicator()
        }
        is UserProfileUiState.Success -> {
            UserProfileContent(
                user = uiState.user,
                onRefresh = viewModel::refreshProfile,
                onUpdateProfile = viewModel::updateProfile
            )
        }
        is UserProfileUiState.Error -> {
            ErrorMessage(
                message = uiState.message,
                onRetry = viewModel::loadUserProfile
            )
        }
    }
}

@Composable
private fun UserProfileContent(
    user: User,
    onRefresh: () -> Unit,
    onUpdateProfile: (User) -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text(
            text = user.name,
            style = MaterialTheme.typography.headlineMedium
        )
        Text(
            text = user.email,
            style = MaterialTheme.typography.bodyLarge
        )
        
        Button(
            onClick = onRefresh,
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Refresh Profile")
        }
    }
}
```

### 2. ViewModel Layer

**Responsibilities:**
- UI state management
- Handling user interactions
- Coordinating with use cases
- Surviving configuration changes

```kotlin
@HiltViewModel
class UserProfileViewModel @Inject constructor(
    private val getUserProfileUseCase: GetUserProfileUseCase,
    private val updateUserProfileUseCase: UpdateUserProfileUseCase
) : ViewModel() {
    
    private val _uiState = MutableStateFlow<UserProfileUiState>(UserProfileUiState.Loading)
    val uiState: StateFlow<UserProfileUiState> = _uiState.asStateFlow()
    
    fun loadUserProfile() {
        viewModelScope.launch {
            _uiState.value = UserProfileUiState.Loading
            
            getUserProfileUseCase()
                .catch { exception ->
                    _uiState.value = UserProfileUiState.Error(
                        message = exception.message ?: "Unknown error occurred"
                    )
                }
                .collect { result ->
                    when (result) {
                        is Result.Success -> {
                            _uiState.value = UserProfileUiState.Success(result.data)
                        }
                        is Result.Error -> {
                            _uiState.value = UserProfileUiState.Error(result.message)
                        }
                    }
                }
        }
    }
    
    fun refreshProfile() {
        loadUserProfile()
    }
    
    fun updateProfile(user: User) {
        viewModelScope.launch {
            updateUserProfileUseCase(user)
                .catch { exception ->
                    _uiState.value = UserProfileUiState.Error(
                        message = "Failed to update profile: ${exception.message}"
                    )
                }
                .collect { result ->
                    when (result) {
                        is Result.Success -> {
                            _uiState.value = UserProfileUiState.Success(result.data)
                        }
                        is Result.Error -> {
                            _uiState.value = UserProfileUiState.Error(result.message)
                        }
                    }
                }
        }
    }
}

// UI State sealed class
sealed class UserProfileUiState {
    object Loading : UserProfileUiState()
    data class Success(val user: User) : UserProfileUiState()
    data class Error(val message: String) : UserProfileUiState()
}
```

### 3. Domain Layer (Use Cases)

**Responsibilities:**
- Business logic implementation
- Repository coordination
- Data transformation

```kotlin
class GetUserProfileUseCase @Inject constructor(
    private val userRepository: UserRepository
) {
    operator fun invoke(): Flow<Result<User>> = flow {
        emit(userRepository.getUserProfile())
    }.flowOn(Dispatchers.IO)
}

class UpdateUserProfileUseCase @Inject constructor(
    private val userRepository: UserRepository
) {
    operator fun invoke(user: User): Flow<Result<User>> = flow {
        emit(userRepository.updateUserProfile(user))
    }.flowOn(Dispatchers.IO)
}
```

### 4. Data Layer (Repository & Data Sources)

**Responsibilities:**
- Data operations
- Caching strategies
- DTO to Domain model mapping

```kotlin
@Singleton
class UserRepositoryImpl @Inject constructor(
    private val remoteDataSource: UserRemoteDataSource,
    private val localDataSource: UserLocalDataSource,
    private val networkMonitor: NetworkMonitor
) : UserRepository {
    
    override suspend fun getUserProfile(): Result<User> {
        return try {
            if (networkMonitor.isOnline()) {
                val remoteUser = remoteDataSource.getUserProfile()
                localDataSource.saveUser(remoteUser.toDomain())
                Result.Success(remoteUser.toDomain())
            } else {
                val cachedUser = localDataSource.getUser()
                if (cachedUser != null) {
                    Result.Success(cachedUser)
                } else {
                    Result.Error("No cached data available")
                }
            }
        } catch (exception: Exception) {
            Result.Error(exception.message ?: "Unknown error")
        }
    }
    
    override suspend fun updateUserProfile(user: User): Result<User> {
        return try {
            val updatedUser = remoteDataSource.updateUserProfile(user.toDto())
            localDataSource.saveUser(updatedUser.toDomain())
            Result.Success(updatedUser.toDomain())
        } catch (exception: Exception) {
            Result.Error(exception.message ?: "Failed to update profile")
        }
    }
}

// Remote Data Source
@Singleton
class UserRemoteDataSource @Inject constructor(
    private val apiService: UserApiService
) {
    suspend fun getUserProfile(): UserDto {
        return apiService.getUserProfile()
    }
    
    suspend fun updateUserProfile(userDto: UserDto): UserDto {
        return apiService.updateUserProfile(userDto)
    }
}

// Local Data Source
@Singleton
class UserLocalDataSource @Inject constructor(
    private val userDao: UserDao
) {
    suspend fun getUser(): User? {
        return userDao.getUser()?.toDomain()
    }
    
    suspend fun saveUser(user: User) {
        userDao.insertUser(user.toEntity())
    }
}
```

## StateFlow Implementation

### Advanced StateFlow Patterns

```kotlin
@HiltViewModel
class SearchViewModel @Inject constructor(
    private val searchUseCase: SearchUseCase
) : ViewModel() {
    
    private val _searchQuery = MutableStateFlow("")
    val searchQuery: StateFlow<String> = _searchQuery.asStateFlow()
    
    private val _searchResults = MutableStateFlow<List<SearchResult>>(emptyList())
    val searchResults: StateFlow<List<SearchResult>> = _searchResults.asStateFlow()
    
    private val _isLoading = MutableStateFlow(false)
    val isLoading: StateFlow<Boolean> = _isLoading.asStateFlow()
    
    // Combine multiple StateFlows
    val uiState: StateFlow<SearchUiState> = combine(
        searchQuery,
        searchResults,
        isLoading
    ) { query, results, loading ->
        SearchUiState(
            query = query,
            results = results,
            isLoading = loading
        )
    }.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000),
        initialValue = SearchUiState()
    )
    
    init {
        // Debounced search
        searchQuery
            .debounce(300)
            .distinctUntilChanged()
            .filter { it.isNotBlank() }
            .onEach { query ->
                performSearch(query)
            }
            .launchIn(viewModelScope)
    }
    
    fun updateSearchQuery(query: String) {
        _searchQuery.value = query
    }
    
    private suspend fun performSearch(query: String) {
        _isLoading.value = true
        try {
            searchUseCase(query).collect { results ->
                _searchResults.value = results
            }
        } catch (exception: Exception) {
            // Handle error
            _searchResults.value = emptyList()
        } finally {
            _isLoading.value = false
        }
    }
}

data class SearchUiState(
    val query: String = "",
    val results: List<SearchResult> = emptyList(),
    val isLoading: Boolean = false
)
```

## Best Practices

### 1. State Management
```kotlin
// ✅ DO: Use sealed classes for complex UI states
sealed class UiState<out T> {
    object Loading : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Error(val message: String) : UiState<Nothing>()
}

// ✅ DO: Use StateFlow for reactive UI updates
private val _uiState = MutableStateFlow<UiState<User>>(UiState.Loading)
val uiState: StateFlow<UiState<User>> = _uiState.asStateFlow()

// ❌ DON'T: Expose MutableStateFlow directly
// val uiState: MutableStateFlow<UiState<User>> = MutableStateFlow(UiState.Loading)
```

### 2. Error Handling
```kotlin
// ✅ DO: Handle errors gracefully
viewModelScope.launch {
    try {
        val result = repository.getData()
        _uiState.value = UiState.Success(result)
    } catch (exception: Exception) {
        _uiState.value = UiState.Error(
            when (exception) {
                is NetworkException -> "Network error. Please check your connection."
                is ServerException -> "Server error. Please try again later."
                else -> "An unexpected error occurred."
            }
        )
    }
}
```

### 3. Resource Management
```kotlin
// ✅ DO: Use SharingStarted.WhileSubscribed for efficient resource usage
val uiState = repository.dataFlow
    .map { data -> UiState.Success(data) }
    .catch { exception -> emit(UiState.Error(exception.message ?: "Unknown error")) }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000), // Stop after 5 seconds of no subscribers
        initialValue = UiState.Loading
    )
```

## Testing

### ViewModel Testing
```kotlin
class UserProfileViewModelTest {
    
    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()
    
    private val mockGetUserProfileUseCase = mockk<GetUserProfileUseCase>()
    private val mockUpdateUserProfileUseCase = mockk<UpdateUserProfileUseCase>()
    
    private lateinit var viewModel: UserProfileViewModel
    
    @Before
    fun setup() {
        viewModel = UserProfileViewModel(
            getUserProfileUseCase = mockGetUserProfileUseCase,
            updateUserProfileUseCase = mockUpdateUserProfileUseCase
        )
    }
    
    @Test
    fun `loadUserProfile should emit success state when use case succeeds`() = runTest {
        // Given
        val expectedUser = User(id = "1", name = "John Doe", email = "john@example.com")
        every { mockGetUserProfileUseCase() } returns flowOf(Result.Success(expectedUser))
        
        // When
        viewModel.loadUserProfile()
        
        // Then
        val uiState = viewModel.uiState.value
        assertThat(uiState).isInstanceOf(UserProfileUiState.Success::class.java)
        assertThat((uiState as UserProfileUiState.Success).user).isEqualTo(expectedUser)
    }
    
    @Test
    fun `loadUserProfile should emit error state when use case fails`() = runTest {
        // Given
        val errorMessage = "Network error"
        every { mockGetUserProfileUseCase() } returns flowOf(Result.Error(errorMessage))
        
        // When
        viewModel.loadUserProfile()
        
        // Then
        val uiState = viewModel.uiState.value
        assertThat(uiState).isInstanceOf(UserProfileUiState.Error::class.java)
        assertThat((uiState as UserProfileUiState.Error).message).isEqualTo(errorMessage)
    }
}
```

### Compose UI Testing
```kotlin
class UserProfileScreenTest {
    
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun userProfileScreen_showsLoadingState() {
        val viewModel = mockk<UserProfileViewModel> {
            every { uiState } returns MutableStateFlow(UserProfileUiState.Loading)
        }
        
        composeTestRule.setContent {
            UserProfileScreen(viewModel = viewModel)
        }
        
        composeTestRule
            .onNodeWithTag("loading_indicator")
            .assertIsDisplayed()
    }
    
    @Test
    fun userProfileScreen_showsUserData() {
        val user = User(id = "1", name = "John Doe", email = "john@example.com")
        val viewModel = mockk<UserProfileViewModel> {
            every { uiState } returns MutableStateFlow(UserProfileUiState.Success(user))
        }
        
        composeTestRule.setContent {
            UserProfileScreen(viewModel = viewModel)
        }
        
        composeTestRule
            .onNodeWithText("John Doe")
            .assertIsDisplayed()
        
        composeTestRule
            .onNodeWithText("john@example.com")
            .assertIsDisplayed()
    }
}
```

## Common Patterns

### 1. Pagination with StateFlow
```kotlin
@HiltViewModel
class ItemListViewModel @Inject constructor(
    private val repository: ItemRepository
) : ViewModel() {
    
    private val _items = MutableStateFlow<List<Item>>(emptyList())
    val items: StateFlow<List<Item>> = _items.asStateFlow()
    
    private val _isLoading = MutableStateFlow(false)
    val isLoading: StateFlow<Boolean> = _isLoading.asStateFlow()
    
    private val _hasMorePages = MutableStateFlow(true)
    val hasMorePages: StateFlow<Boolean> = _hasMorePages.asStateFlow()
    
    private var currentPage = 0
    
    fun loadNextPage() {
        if (_isLoading.value || !_hasMorePages.value) return
        
        viewModelScope.launch {
            _isLoading.value = true
            try {
                val newItems = repository.getItems(page = currentPage)
                if (newItems.isEmpty()) {
                    _hasMorePages.value = false
                } else {
                    _items.value = _items.value + newItems
                    currentPage++
                }
            } catch (exception: Exception) {
                // Handle error
            } finally {
                _isLoading.value = false
            }
        }
    }
    
    fun refresh() {
        currentPage = 0
        _items.value = emptyList()
        _hasMorePages.value = true
        loadNextPage()
    }
}
```

### 2. Form Validation
```kotlin
@HiltViewModel
class RegistrationViewModel @Inject constructor(
    private val authRepository: AuthRepository
) : ViewModel() {
    
    private val _email = MutableStateFlow("")
    val email: StateFlow<String> = _email.asStateFlow()
    
    private val _password = MutableStateFlow("")
    val password: StateFlow<String> = _password.asStateFlow()
    
    private val _confirmPassword = MutableStateFlow("")
    val confirmPassword: StateFlow<String> = _confirmPassword.asStateFlow()
    
    val isFormValid: StateFlow<Boolean> = combine(
        email,
        password,
        confirmPassword
    ) { email, password, confirmPassword ->
        email.isValidEmail() && 
        password.length >= 8 && 
        password == confirmPassword
    }.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(),
        initialValue = false
    )
    
    fun updateEmail(newEmail: String) {
        _email.value = newEmail
    }
    
    fun updatePassword(newPassword: String) {
        _password.value = newPassword
    }
    
    fun updateConfirmPassword(newConfirmPassword: String) {
        _confirmPassword.value = newConfirmPassword
    }
    
    fun register() {
        if (!isFormValid.value) return
        
        viewModelScope.launch {
            // Perform registration
        }
    }
}
```

## 🔗 Resources

- [[Android Architecture Components](https://developer.android.com/topic/architecture)](https://developer.android.com/topic/architecture)
- [[Jetpack Compose State Management](https://developer.android.com/jetpack/compose/state)](https://developer.android.com/jetpack/compose/state)
- [[Kotlin Flow Documentation](https://kotlinlang.org/docs/flow.html)](https://kotlinlang.org/docs/flow.html)
- [[Android Testing Guide](https://developer.android.com/training/testing)](https://developer.android.com/training/testing)

## 📝 License

This guide is provided under the MIT License. Feel free to use and modify for your projects.

---

**Happy coding!** 🚀