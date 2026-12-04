# Clean Architecture in Flutter: Complete WH Questions Guide

## Complete Clean Architecture with WH Questions

```
lib/
├── core/                            WHAT is shared across ALL features?
├── features/
│   ├── auth/
│   │   ├── domain/                  WHAT does the business need?
│   │   │   ├── entities/            WHAT is the business concept?
│   │   │   ├── repositories/        WHAT operations are available?
│   │   │   └── usecases/            WHAT can users do?
│   │   ├── data/                    WHERE & HOW do we get/store data?
│   │   │   ├── models/              HOW is data structured externally?
│   │   │   ├── datasources/         WHERE does data come from?
│   │   │   └── repositories/        HOW do we coordinate data sources?
│   │   └── presentation/            HOW do users interact with features?
│   │       ├── bloc/                HOW do we manage UI state?
│   │       ├── pages/               WHAT screens do users see?
│   │       └── widgets/             WHAT UI components are reused?
```

---

## Detailed WH Questions for Each Folder

---

### **1. CORE** (`core/`)

**Question:** **WHAT is shared across ALL features?**

```
core/
├── error/
│   ├── exceptions.dart       WHAT technical errors can occur?
│   └── failures.dart         WHAT business failures can happen?
├── network/
│   └── network_info.dart     HOW do we check internet connectivity?
├── usecases/
│   └── usecase.dart          WHAT pattern do all usecases follow?
├── utils/
│   ├── constants.dart        WHAT values are used everywhere?
│   └── validators.dart       HOW do we validate input across features?
└── widgets/
    ├── loading_widget.dart   WHAT loading UI is reused?
    └── error_widget.dart     WHAT error UI is reused?
```

#### **core/error/**

**`exceptions.dart`** - **WHAT technical errors can the data layer throw?**

```dart
// Technical errors from external services
class ServerException implements Exception {}     // WHAT: Server is down
class CacheException implements Exception {}      // WHAT: Local storage failed
class NetworkException implements Exception {}    // WHAT: No internet
class AuthException implements Exception {        // WHAT: Authentication failed
  final String message;
  AuthException(this.message);
}
```

**`failures.dart`** - **WHAT business failures can happen in the domain?**

```dart
// Business errors returned to use cases
abstract class Failure {
  final String message;
  const Failure(this.message);
}

class ServerFailure extends Failure {}      // WHAT: Backend problem
class CacheFailure extends Failure {}       // WHAT: Storage problem
class NetworkFailure extends Failure {}     // WHAT: Connectivity problem
class AuthFailure extends Failure {}        // WHAT: Login/signup problem
```

**Why separate?**
- Exceptions = **WHAT went wrong technically** (data layer throws)
- Failures = **WHAT went wrong from business perspective** (domain layer returns)

---

#### **core/network/**

**`network_info.dart`** - **HOW do we check if the device has internet?**

```dart
abstract class NetworkInfo {
  Future<bool> get isConnected;  // HOW: Check connectivity
}

class NetworkInfoImpl implements NetworkInfo {
  final InternetConnectionChecker connectionChecker;

  @override
  Future<bool> get isConnected => connectionChecker.hasConnection;
}
```

**Why here?** Multiple features need to check "**WHAT is the network status?**"

---

#### **core/usecases/**

**`usecase.dart`** - **WHAT contract should all usecases follow?**

```dart
abstract class UseCase<Type, Params> {
  Future<Either<Failure, Type>> call(Params params);
}

class NoParams {}  // WHAT: For usecases with no input
```

**Why?** Defines **WHAT pattern** all usecases follow for consistency.

---

#### **core/utils/**

**`validators.dart`** - **HOW do we validate user input consistently?**

```dart
class Validators {
  // HOW: Validate email format
  static String? validateEmail(String? value) { }
  
  // HOW: Validate password strength
  static String? validatePassword(String? value) { }
}
```

**Why here?** Validation logic is **WHAT rule** applies across features.

---

### **2. DOMAIN LAYER** (`features/auth/domain/`)

**Question:** **WHAT does the business need?** (Business logic, rules, and requirements)

---

#### **domain/entities/** 

**Question:** **WHAT are the core business concepts?**

```dart
// features/auth/domain/entities/user.dart

// WHAT IS A USER in our business?
class User {
  final String id;           // WHAT: User identifier
  final String email;        // WHAT: User's email
  final String? displayName; // WHAT: User's name (optional)
  final DateTime createdAt;  // WHAT: When user joined

  const User({
    required this.id,
    required this.email,
    this.displayName,
    required this.createdAt,
  });
}
```

**Why entities?**
- Represents **WHAT exists** in your business domain
- Pure Dart (no dependencies)
- The "truth" of **WHAT a user IS**, independent of storage format

---

#### **domain/repositories/**

**Question:** **WHAT operations are available for this feature?**

```dart
// features/auth/domain/repositories/auth_repository.dart

// WHAT CAN WE DO with authentication?
abstract class AuthRepository {
  // WHAT: Can we create a new account?
  Future<Either<Failure, User>> createAccount({
    required String email,
    required String password,
  });

  // WHAT: Can we sign in?
  Future<Either<Failure, User>> signIn({
    required String email,
    required String password,
  });

  // WHAT: Can we sign out?
  Future<Either<Failure, void>> signOut();

  // WHAT: Can we delete an account?
  Future<Either<Failure, void>> deleteAccount();

  // WHAT: Can we change email?
  Future<Either<Failure, User>> changeEmail({
    required String newEmail,
    required String password,
  });

  // WHAT: Can we get current user?
  Future<Either<Failure, User?>> getCurrentUser();
}
```

**Why abstract repository?**
- Defines **WHAT capabilities** exist
- Doesn't say **HOW** they're implemented
- Domain layer says "I need these operations" without knowing implementation

---

#### **domain/usecases/**

**Question:** **WHAT can users actually DO?** (User actions/business operations)

```dart
// features/auth/domain/usecases/sign_in.dart

// WHAT ACTION: User wants to sign in
class SignIn implements UseCase<User, SignInParams> {
  final AuthRepository repository;

  SignIn(this.repository);

  @override
  Future<Either<Failure, User>> call(SignInParams params) async {
    // WHAT TO DO: Ask repository to sign in
    return await repository.signIn(
      email: params.email,
      password: params.password,
    );
  }
}

// WHAT INPUT: What information is needed?
class SignInParams {
  final String email;
  final String password;

  SignInParams({required this.email, required this.password});
}
```

**Other usecases answer:**
- `create_account.dart` → **WHAT:** User wants to create account
- `sign_out.dart` → **WHAT:** User wants to sign out
- `delete_account.dart` → **WHAT:** User wants to delete account
- `change_email.dart` → **WHAT:** User wants to change email
- `get_current_user.dart` → **WHAT:** App wants to check who's logged in

**Why separate files?**
- Each file answers: "**WHAT is this specific action?**"
- Single Responsibility Principle
- Easy to find, test, and modify

---

### **3. DATA LAYER** (`features/auth/data/`)

**Question:** **WHERE & HOW do we get/store data?** (Implementation details)

---

#### **data/models/**

**Question:** **HOW is data structured in external systems?** (API/Database format)

```dart
// features/auth/data/models/user_model.dart

// HOW IS USER STORED in Firebase/API?
class UserModel extends User {
  const UserModel({
    required String id,
    required String email,
    String? displayName,
    required DateTime createdAt,
  }) : super(id: id, email: email, displayName: displayName, createdAt: createdAt);

  // HOW: Convert FROM Firebase/API format TO our app format
  factory UserModel.fromJson(Map<String, dynamic> json) {
    return UserModel(
      id: json['uid'] ?? json['id'],          // WHERE: API calls it 'uid'
      email: json['email'],                    // WHERE: API calls it 'email'
      displayName: json['displayName'],        // WHERE: API calls it 'displayName'
      createdAt: DateTime.parse(json['createdAt']),
    );
  }

  // HOW: Convert FROM our app format TO Firebase/API format
  Map<String, dynamic> toJson() {
    return {
      'uid': id,
      'email': email,
      'displayName': displayName,
      'createdAt': createdAt.toIso8601String(),
    };
  }

  // HOW: Convert FROM Firebase User object TO our format
  factory UserModel.fromFirebaseUser(dynamic firebaseUser) {
    return UserModel(
      id: firebaseUser.uid,
      email: firebaseUser.email,
      displayName: firebaseUser.displayName,
      createdAt: firebaseUser.metadata.creationTime ?? DateTime.now(),
    );
  }
}
```

**Why models?**
- Handles **HOW data is formatted** externally vs internally
- API says "uid", our domain says "id" → Model translates
- API format changes? Only model changes

---

#### **data/datasources/**

**Question:** **WHERE does data actually come from?** (The actual API/DB calls)

```dart
// features/auth/data/datasources/auth_remote_datasource.dart

// WHERE: Data comes from Firebase Authentication
abstract class AuthRemoteDataSource {
  // WHERE & HOW: Sign in using Firebase
  Future<UserModel> signIn({required String email, required String password});
  
  // WHERE & HOW: Create account using Firebase
  Future<UserModel> createAccount({required String email, required String password});
  
  // WHERE & HOW: Sign out from Firebase
  Future<void> signOut();
  
  // WHERE & HOW: Delete account from Firebase
  Future<void> deleteAccount();
}

class AuthRemoteDataSourceImpl implements AuthRemoteDataSource {
  final FirebaseAuth firebaseAuth;  // WHERE: Firebase is our remote source

  AuthRemoteDataSourceImpl({required this.firebaseAuth});

  @override
  Future<UserModel> signIn({
    required String email,
    required String password,
  }) async {
    try {
      // WHERE & HOW: Actual Firebase API call!
      final credential = await firebaseAuth.signInWithEmailAndPassword(
        email: email,
        password: password,
      );

      if (credential.user == null) {
        throw AuthException('Sign in failed');
      }

      // HOW: Convert Firebase format to our format
      return UserModel.fromFirebaseUser(credential.user!);
    } on FirebaseAuthException catch (e) {
      // WHAT WENT WRONG: Map Firebase errors
      throw AuthException(_mapFirebaseError(e.code));
    }
  }

  @override
  Future<UserModel> createAccount({
    required String email,
    required String password,
  }) async {
    try {
      // WHERE & HOW: Actual Firebase API call!
      final credential = await firebaseAuth.createUserWithEmailAndPassword(
        email: email,
        password: password,
      );

      if (credential.user == null) {
        throw AuthException('Account creation failed');
      }

      return UserModel.fromFirebaseUser(credential.user!);
    } on FirebaseAuthException catch (e) {
      throw AuthException(_mapFirebaseError(e.code));
    }
  }

  @override
  Future<void> signOut() async {
    try {
      // WHERE & HOW: Actual Firebase sign out!
      await firebaseAuth.signOut();
    } catch (e) {
      throw AuthException('Sign out failed');
    }
  }

  @override
  Future<void> deleteAccount() async {
    try {
      final user = firebaseAuth.currentUser;
      if (user == null) throw AuthException('No user signed in');
      
      // WHERE & HOW: Actual Firebase delete!
      await user.delete();
    } on FirebaseAuthException catch (e) {
      throw AuthException(_mapFirebaseError(e.code));
    }
  }

  // HOW: Map Firebase error codes to readable messages
  String _mapFirebaseError(String code) {
    switch (code) {
      case 'weak-password':
        return 'Password is too weak';
      case 'email-already-in-use':
        return 'Email already in use';
      case 'user-not-found':
      case 'wrong-password':
        return 'Invalid email or password';
      default:
        return 'Authentication failed';
    }
  }
}
```

```dart
// features/auth/data/datasources/auth_local_datasource.dart

// WHERE: Data is stored in local device storage
abstract class AuthLocalDataSource {
  // WHERE & HOW: Save user data locally
  Future<void> cacheUser(UserModel user);
  
  // WHERE & HOW: Get cached user data
  Future<UserModel?> getCachedUser();
  
  // WHERE & HOW: Clear cached data
  Future<void> clearCache();
}

class AuthLocalDataSourceImpl implements AuthLocalDataSource {
  final SharedPreferences sharedPreferences;  // WHERE: SharedPreferences is our local storage

  AuthLocalDataSourceImpl({required this.sharedPreferences});

  static const CACHED_USER = 'CACHED_USER';

  @override
  Future<void> cacheUser(UserModel user) async {
    // WHERE & HOW: Save to SharedPreferences!
    await sharedPreferences.setString(
      CACHED_USER,
      json.encode(user.toJson()),
    );
  }

  @override
  Future<UserModel?> getCachedUser() async {
    // WHERE & HOW: Read from SharedPreferences!
    final jsonString = sharedPreferences.getString(CACHED_USER);
    
    if (jsonString != null) {
      return UserModel.fromJson(json.decode(jsonString));
    }
    return null;
  }

  @override
  Future<void> clearCache() async {
    // WHERE & HOW: Delete from SharedPreferences!
    await sharedPreferences.remove(CACHED_USER);
  }
}
```

**Why data sources?**
- **WHERE:** Specifies the actual data origin (Firebase, API, Database, Cache)
- **HOW:** Contains the actual technical API calls
- **WHAT:** Throws exceptions when things go wrong

---

#### **data/repositories/**

**Question:** **HOW do we coordinate multiple data sources?** (The brain/orchestrator)

```dart
// features/auth/data/repositories/auth_repository_impl.dart

// HOW: Implement the domain contract with actual data logic
class AuthRepositoryImpl implements AuthRepository {
  final AuthRemoteDataSource remoteDataSource;  // WHERE: Remote (Firebase)
  final AuthLocalDataSource localDataSource;    // WHERE: Local (Cache)
  final NetworkInfo networkInfo;                // HOW: Check network

  AuthRepositoryImpl({
    required this.remoteDataSource,
    required this.localDataSource,
    required this.networkInfo,
  });

  @override
  Future<Either<Failure, User>> signIn({
    required String email,
    required String password,
  }) async {
    // HOW: Check network first
    if (!await networkInfo.isConnected) {
      return const Left(NetworkFailure());
    }

    try {
      // WHERE: Get from remote (Firebase)
      final userModel = await remoteDataSource.signIn(
        email: email,
        password: password,
      );
      
      // HOW: Cache locally for later
      await localDataSource.cacheUser(userModel);
      
      // HOW: Convert exception-based to failure-based
      return Right(userModel);
    } on AuthException catch (e) {
      // WHAT WENT WRONG: Convert to domain failure
      return Left(AuthFailure(e.message));
    } catch (e) {
      return const Left(ServerFailure());
    }
  }

  @override
  Future<Either<Failure, User?>> getCurrentUser() async {
    try {
      // WHERE: Try remote first (most up-to-date)
      final remoteUser = await remoteDataSource.getCurrentUser();
      
      if (remoteUser != null) {
        // HOW: Update cache with fresh data
        await localDataSource.cacheUser(remoteUser);
        return Right(remoteUser);
      }
      
      // WHERE: Fallback to local cache
      final cachedUser = await localDataSource.getCachedUser();
      return Right(cachedUser);
    } catch (e) {
      // WHERE: Even on error, try cache
      try {
        final cachedUser = await localDataSource.getCachedUser();
        return Right(cachedUser);
      } catch (_) {
        return Right(null);
      }
    }
  }

  @override
  Future<Either<Failure, void>> signOut() async {
    try {
      // WHERE: Sign out from remote
      await remoteDataSource.signOut();
      
      // WHERE: Clear local cache
      await localDataSource.clearCache();
      
      return const Right(null);
    } on AuthException catch (e) {
      return Left(AuthFailure(e.message));
    }
  }

  @override
  Future<Either<Failure, void>> deleteAccount() async {
    if (!await networkInfo.isConnected) {
      return const Left(NetworkFailure());
    }

    try {
      // WHERE: Delete from remote
      await remoteDataSource.deleteAccount();
      
      // WHERE: Clear from local
      await localDataSource.clearCache();
      
      return const Right(null);
    } on AuthException catch (e) {
      return Left(AuthFailure(e.message));
    }
  }
}
```

**Why repository implementation?**
- **WHERE:** Decides which data source to use (remote, local, or both)
- **HOW:** Coordinates between multiple sources
- **HOW:** Converts technical exceptions to business failures
- **WHAT STRATEGY:** Implements data flow logic (cache-first, online-first, etc.)

---

### **4. PRESENTATION LAYER** (`features/auth/presentation/`)

**Question:** **HOW do users interact with the feature?** (UI & State Management)

---

#### **presentation/bloc/**

**Question:** **HOW do we manage UI state and user actions?**

```dart
// features/auth/presentation/bloc/auth_event.dart

// WHAT ACTIONS can users trigger?
abstract class AuthEvent {}

class SignUpRequested extends AuthEvent {
  // WHAT DATA is needed for signup?
  final String email;
  final String password;
  final String? displayName;
}

class SignInRequested extends AuthEvent {
  // WHAT DATA is needed for signin?
  final String email;
  final String password;
}

class SignOutRequested extends AuthEvent {}
class DeleteAccountRequested extends AuthEvent {}
class CheckAuthStatus extends AuthEvent {}
```

```dart
// features/auth/presentation/bloc/auth_state.dart

// WHAT STATES can the UI be in?
abstract class AuthState {}

class AuthInitial extends AuthState {}         // WHAT: App just started
class AuthLoading extends AuthState {}          // WHAT: Processing auth action
class Authenticated extends AuthState {         // WHAT: User is logged in
  final User user;                              // WHO: Which user?
  Authenticated({required this.user});
}
class Unauthenticated extends AuthState {}      // WHAT: No user logged in
class AuthError extends AuthState {             // WHAT: Something went wrong
  final String message;                         // WHY: What went wrong?
  AuthError({required this.message});
}
```

```dart
// features/auth/presentation/bloc/auth_bloc.dart

// HOW: Manage authentication state
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final CreateAccount createAccount;     // WHAT CAN DO: Create account usecase
  final SignIn signIn;                   // WHAT CAN DO: Sign in usecase
  final SignOut signOut;                 // WHAT CAN DO: Sign out usecase
  final DeleteAccount deleteAccount;     // WHAT CAN DO: Delete account usecase
  final GetCurrentUser getCurrentUser;   // WHAT CAN DO: Get current user usecase

  AuthBloc({
    required this.createAccount,
    required this.signIn,
    required this.signOut,
    required this.deleteAccount,
    required this.getCurrentUser,
  }) : super(AuthInitial()) {
    on<SignInRequested>(_onSignInRequested);
    on<SignUpRequested>(_onSignUpRequested);
    on<SignOutRequested>(_onSignOutRequested);
    on<DeleteAccountRequested>(_onDeleteAccountRequested);
    on<CheckAuthStatus>(_onCheckAuthStatus);
  }

  // HOW: Handle sign in request
  Future<void> _onSignInRequested(
    SignInRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthLoading());  // WHAT STATE: Loading

    // WHAT TO DO: Call the sign in usecase
    final result = await signIn(SignInParams(
      email: event.email,
      password: event.password,
    ));

    // HOW: Handle result
    result.fold(
      (failure) => emit(AuthError(message: failure.message)),  // WHAT: Failed
      (user) => emit(Authenticated(user: user)),                // WHAT: Success
    );
  }

  // ... other event handlers
}
```

**Why BLoC?**
- **WHAT:** Manages all possible UI states
- **HOW:** Coordinates between UI events and usecases
- **WHEN:** Emits new states when data changes
- **WHERE:** Single source of truth for auth state

---

#### **presentation/pages/**

**Question:** **WHAT screens do users see?**

```dart
// features/auth/presentation/pages/login_page.dart

// WHAT SCREEN: Login page
class LoginPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Login')),
      body: BlocConsumer<AuthBloc, AuthState>(
        // WHEN: Listen to auth state changes
        listener: (context, state) {
          if (state is Authenticated) {
            // WHERE TO GO: Navigate to home when authenticated
            Navigator.pushReplacementNamed(context, '/home');
          } else if (state is AuthError) {
            // WHAT TO SHOW: Show error message
            ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(content: Text(state.message)),
            );
          }
        },
        // HOW: Build UI based on state
        builder: (context, state) {
          if (state is AuthLoading) {
            // WHAT TO SHOW: Loading indicator
            return Center(child: CircularProgressIndicator());
          }

          return LoginForm();  // WHAT TO SHOW: Login form
        },
      ),
    );
  }
}
```

```dart
// features/auth/presentation/pages/register_page.dart

// WHAT SCREEN: Registration page
class RegisterPage extends StatelessWidget {
  // Similar structure asking: WHAT do users see and do here?
}
```

```dart
// features/auth/presentation/pages/profile_page.dart

// WHAT SCREEN: User profile management
class ProfilePage extends StatelessWidget {
  // WHAT ACTIONS: Change email, delete account, sign out
}
```

**Why pages?**
- **WHAT:** Each file represents one screen
- **WHERE:** Users navigate between these screens
- **WHEN:** Shows different UI based on BLoC state

---

#### **presentation/widgets/**

**Question:** **WHAT UI components are reused?**

```dart
// features/auth/presentation/widgets/email_input_field.dart

// WHAT WIDGET: Reusable email input field
class EmailInputField extends StatelessWidget {
  final TextEditingController controller;
  
  // WHAT DOES IT DO: Validates and displays email input
  @override
  Widget build(BuildContext context) {
    return TextFormField(
      controller: controller,
      keyboardType: TextInputType.emailAddress,
      decoration: InputDecoration(
        labelText: 'Email',
        prefixIcon: Icon(Icons.email),
      ),
      validator: Validators.validateEmail,  // HOW: Validate input
    );
  }
}
```

```dart
// features/auth/presentation/widgets/password_input_field.dart

// WHAT WIDGET: Reusable password input field
class PasswordInputField extends StatelessWidget {
  final TextEditingController controller;
  
  // WHAT DOES IT DO: Validates and displays password input with visibility toggle
}
```

```dart
// features/auth/presentation/widgets/auth_button.dart

// WHAT WIDGET: Reusable styled button for auth actions
class AuthButton extends StatelessWidget {
  final String label;        // WHAT TEXT: Button text
  final VoidCallback onPressed;  // WHAT ACTION: What happens on tap?
  
  // HOW: Consistent button styling across auth screens
}
```

**Why widgets?**
- **WHAT:** Reusable UI components
- **WHERE:** Used across multiple pages in the feature
- **WHY:** DRY principle (Don't Repeat Yourself)

---

## Complete WH Questions Summary Table

| Layer/Folder | WH Question | Example Answer |
|--------------|-------------|----------------|
| **core/** | WHAT is shared everywhere? | Error handling, validators, network check |
| **core/error/exceptions.dart** | WHAT technical errors happen? | ServerException, CacheException |
| **core/error/failures.dart** | WHAT business failures occur? | ServerFailure, AuthFailure |
| **domain/entities/** | WHAT are the business concepts? | User, NewsArticle |
| **domain/repositories/** | WHAT operations are available? | signIn(), createAccount(), fetchNews() |
| **domain/usecases/** | WHAT can users DO? | Sign in, Create account, Save favorite |
| **data/models/** | HOW is data formatted externally? | UserModel with fromJson/toJson |
| **data/datasources/** | WHERE does data come from? | Firebase, REST API, SQLite |
| **data/repositories/** | HOW do we coordinate sources? | Check network, call remote, cache local |
| **presentation/bloc/** | HOW do we manage UI state? | Loading, Success, Error states |
| **presentation/pages/** | WHAT screens exist? | LoginPage, HomePage, ProfilePage |
| **presentation/widgets/** | WHAT UI components are reused? | EmailInput, CustomButton |

---

## Quick Reference: "Ask These Questions"

When creating any file, ask:

### **For Domain Layer:**
- **WHAT** does the business need?
- **WHAT** concepts exist? (Entity)
- **WHAT** operations are possible? (Repository interface)
- **WHAT** can users do? (Use case)

### **For Data Layer:**
- **WHERE** does data come from? (Data source)
- **HOW** is it formatted? (Model)
- **HOW** do we coordinate sources? (Repository implementation)

### **For Presentation Layer:**
- **WHAT** can users see? (Pages)
- **WHAT** components are reused? (Widgets)
- **HOW** do we manage state? (BLoC/Cubit)
- **WHAT** states are possible? (States)
- **WHAT** actions can users trigger? (Events)

---

## The Flow with WH Questions

**User wants to sign in:**

1. **User** taps button → **WHAT ACTION?** Sign in
2. **Widget** dispatches event → **HOW TO NOTIFY?** SignInRequested event
3. **BLoC** receives event → **WHAT TO DO?** Call use case
4. **Use Case** executes → **WHAT OPERATION?** Sign in operation
5. **Repository Interface** → **WHAT CONTRACT?** signIn() method
6. **Repository Implementation** → **HOW TO DO IT?** Check network, call remote
7. **Data Source** → **WHERE TO GET DATA?** Firebase API call
8. **Model** → **HOW TO CONVERT?** Firebase format → App format
9. **Repository** → **HOW TO REPORT?** Convert exception to failure
10. **Use Case** → **WHAT RESULT?** Success or failure
11. **BLoC** → **WHAT STATE?** Authenticated or Error
12. **UI** → **WHAT TO SHOW?** Navigate to home or show error

---

## Remember

- **Domain** = Business rules (WHAT)
- **Data** = Implementation (WHERE & HOW)
- **Presentation** = User interface (HOW users interact)

Use these questions as your guide whenever you're unsure where code belongs!
