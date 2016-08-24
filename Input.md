#Устройства ввода
Следить за состоянием устройств ввода позволяет модуль `Input`. Из него вы можете получить текущее состояние клавиш, положение и количество курсоров, ориентацию гироскопа для мобильных устройств. Модуль хранит в себе текущее состояние устройств ввода и обновляется каждый кадр.

### Свойства
```C++
Getter<bool>  cursorPressed;    
```
your text

*** 
```C++
Getter<bool>  cursorDown;    
``` 
your text

*** 
```C++        
Getter<bool>  cursorReleased;    
``` 
your text

*** 
```C++    
Getter<bool>  altCursorPressed;    
``` 
your text

*** 
```C++  
Getter<bool>  altCursorDown;    
``` 
your text

*** 
```C++     
Getter<bool>  altCursorReleased;    
``` 
your text

*** 
```C++ 
Getter<bool>  alt2CursorPressed;    
``` 
your text

*** 
```C++ 
Getter<bool>  alt2CursorDown;    
``` 
your text

*** 
```C++	 
Getter<bool>  alt2CursorReleased;    
``` 
your text

*** 
```C++
Getter<Vec2F> cursorPos;    
``` 
your text

*** 
```C++         
Getter<Vec2F> cursorDelta;    
``` 
your text

*** 
```C++       

Input();    
``` 
your text

*** 
```C++

bool IsKeyPressed(KeyboardKey key) const;    
``` 
your text

*** 
```C++

bool IsKeyDown(KeyboardKey key) const;    
``` 
your text

*** 
```C++

bool IsKeyReleased(KeyboardKey key) const;    
``` 
your text

*** 
```C++

bool IsKeyRepeating(KeyboardKey key, float delay = 0.04f, float beginDelay = 0.5f) const;    
``` 
your text

*** 
```C++

float GetKeyPressingTime(KeyboardKey key) const;    
``` 
your text

*** 
```C++

Vec2F GetCursorPos(CursorId id = 0) const;    
``` 
your text

*** 
```C++

bool IsCursorPressed(CursorId id = 0) const;    
``` 
your text

*** 
```C++

bool IsCursorDown(CursorId id = 0) const;    
``` 
your text

*** 
```C++

bool IsCursorReleased(CursorId id = 0) const;    
``` 
your text

*** 
```C++

float GetCursorPressingTime(CursorId id = 0) const;    
``` 
your text

*** 
```C++

Vec2F GetCursorDelta(CursorId id = 0) const;    
``` 
your text

*** 
```C++

bool IsRightMousePressed() const;    
``` 
your text

*** 
```C++

bool IsRightMouseDown() const;    
``` 
your text

*** 
```C++

bool IsRightMouseReleased() const;    
``` 
your text

*** 
```C++

float GetRightMousePressedTime() const;    
``` 
your text

*** 
```C++

bool IsMiddleMousePressed() const;    
``` 
your text

*** 
```C++

bool IsMiddleMouseDown() const;    
``` 
your text

*** 
```C++

bool IsMiddleMouseReleased() const;    
``` 
your text

*** 
```C++

float GetMiddleMousePressedTime() const;    
``` 
your text

*** 
```C++

float GetMouseWheelDelta() const;    
``` 
your text

*** 
```C++

Cursor* GetCursor(CursorId id = 0);    
``` 
your text

*** 
```C++

const CursorsVec& GetCursors() const;    
``` 
your text

*** 
```C++

const CursorsVec& GetReleasedCursors() const;    
``` 
your text

*** 
```C++

KeysVec const& GetPressedKeys() const;    
``` 
your text

*** 
```C++

KeysVec const& GetDownKeys() const;    
``` 
your text

*** 
```C++

KeysVec const& GetReleasedKeys() const;    
``` 
your text

*** 
```C++

void Update(float dt);    
``` 
your text

*** 

```C++
KeysVec mPressedKeys;    
``` 
your text

*** 
```C++         
KeysVec mDownKeys;    
``` 
your text

*** 
```C++            
KeysVec mReleasedKeys;    
``` 
your text

*** 
```C++        

CursorsVec mCursors;    
``` 
your text

*** 
```C++             
CursorsVec mReleasedCursors;    
``` 
your text

*** 
```C++     
Vec2F mMainCursorPos;    
``` 
your text

*** 
```C++       
Vec2F mMainCursorDelta;    
``` 
your text

*** 
```C++    
float mMouseWheelDelta = 0;    
``` 
your text

*** 
```C++ 
void KeyPressed(KeyboardKey key);    
``` 
your text

*** 
```C++
void KeyReleased(KeyboardKey key);    
``` 
your text

*** 
```C++
int CursorPressed(const Vec2F& pos);    
``` 
your text

*** 
```C++
void SetCursorPos(const Vec2F& pos, CursorId id = 0);    
``` 
your text

*** 
```C++
void CursorReleased(CursorId id = 0);    
``` 
your text

*** 
```C++
void AltCursorPressed(const Vec2F& pos);    
``` 
your text

*** 
```C++
void AltCursorReleased();    
``` 
your text

*** 
```C++
void Alt2CursorPressed(const Vec2F& pos);    
``` 
your text

*** 
```C++
void Alt2CursorReleased();    
``` 
your text

*** 
```C++
void SetMouseWheelDelta(float delta);    
``` 
your text

*** 
```C++
bool IsMainCursorPressed();    
``` 
your text

*** 
```C++
bool IsMainCursorDown();    
``` 
your text

*** 
```C++
bool IsMainCursorReleased();    
``` 
your text

*** 
```C++
Vec2F GetMainCursorPos();    
``` 
your text

*** 
```C++
Vec2F GetMainCursorDelta();    
``` 
your text

*** 
```C++
void InitializeProperties();    
``` 
your text

*** 

### Описание курсора `struct Cursor`

```C++
Vec2F position;    
``` 
your text

*** 
```C++
Vec2F delta;    
``` 
your text

*** 
```C++      
CursorId id;    
``` 
your text

*** 
```C++       
float pressedTime;    
``` 
your text

*** 
```C++ 
bool isPressed;    
``` 
your text

*** 
```C++ 
Cursor(const Vec2F& position = Vec2F(), CursorId id = 0);    
``` 
your text

*** 
```C++
bool operator==(const Cursor& other);    
``` 
your text

***
### Описание состояния клавиши `struct Key`

```C++
KeyboardKey keyCode;    
``` 
your text

*** 
```C++ 
float pressedTime;    
``` 
your text

*** 
```C++ 
Key(KeyboardKey key = 0);    
``` 
your text

*** 
```C++
bool operator==(const Key& other) const;    
``` 
your text

*** 
```C++
bool operator==(KeyboardKey key) const;    
``` 
your text

*** 