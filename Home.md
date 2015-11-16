<pre style="background:#fff;color:#3b3b3b">
    <span style="color:#af82d4">// -----------</span>
    <span style="color:#af82d4">// Application</span>
    <span style="color:#af82d4">// -----------</span>
    <span style="color:#ff5600">class</span> <span style="color:#21439c">Application</span>: public Singleton&lt;Application>, public ApplicationBase
    {
    public:
        Function&lt;<span style="color:#45ae34;font-weight:700">void</span>()> onActivatedEvent;   // On Activated event callbacks
        Function&lt;<span style="color:#45ae34;font-weight:700">void</span>()> onDeactivatedEvent; // On deactivated event callbacks
        Function&lt;<span style="color:#45ae34;font-weight:700">void</span>()> onStartedEvent;     // On started event callbacks
        Function&lt;<span style="color:#45ae34;font-weight:700">void</span>()> onClosingEvent;     // On closing event callbacks
        Function&lt;<span style="color:#45ae34;font-weight:700">void</span>()> onResizingEvent;    // On resized app window callbacks. Ignoring on mobiles/tables
        Function&lt;<span style="color:#45ae34;font-weight:700">void</span>()> onMovingEvent;      // On moving app window callbacks. Ignoring on mobiles/tables

        Property&lt;bool>   fullscreen;         // Full screen/window changing property
        Property&lt;bool>   resizible;          // Resizible window property
        Property&lt;Vec2I>  windowSize;         // Window frame size property
        Property&lt;Vec2I>  windowContentSize;  // Window content frame size property
        Property&lt;Vec2I>  windowPosition;     // Window position on screen property
        Property&lt;String> windowCaption;      // Window caption property

        // Default constructor
        Application();

        // Destructor 
        virtual ~<span style="color:#45ae34;font-weight:700">Application</span>();

        // Returns pointer to log object
        virtual Ptr&lt;LogStream> GetLog() const;

        // Returns pointer to input message object
        virtual Ptr&lt;Input> GetInput() const;

        // Returns pointer to project config
        virtual Ptr&lt;ProjectConfig> GetProjectConfig() const;

        // Returns pointer to time utilities object
        virtual Ptr&lt;Time> GetTime() const;

        // Launching application cycle
        virtual void <span style="color:#0053ff;font-weight:700">Launch</span>();

        // Makes application fullscreen. On mobiles/tablets has no effect, just ignoring
        virtual void <span style="color:#0053ff;font-weight:700">SetFullscreen</span>(bool fullscreen = true);

        // Return true, if application is fullscreen On mobiles/tables always true
        virtual bool <span style="color:#0053ff;font-weight:700">IsFullScreen</span>() const;

        // Sets application window as resizible. On mobiles/tablets has no effect, just ignoring
        virtual void <span style="color:#0053ff;font-weight:700">SetResizible</span>(bool resizible);

        // Returns true, if application is resizible. On mobiles/tablets always returns false
        virtual bool <span style="color:#0053ff;font-weight:700">IsResizible</span>() const;

        // Sets application window size. On mobiles/tablets has no effect, just ignoring
        virtual void <span style="color:#0053ff;font-weight:700">SetWindowSize</span>(const Vec2I&amp; size);

        // Returns application window size. On mobiles/tablets returns content size
        virtual Vec2I <span style="color:#0053ff;font-weight:700">GetWindowSize</span>() const;

        // Sets application window position. On mobiles/tablets has no effect, just ignoring
        virtual void <span style="color:#0053ff;font-weight:700">SetWindowPosition</span>(const Vec2I&amp; position);

        // Returns application window position. On mobiles/tablets return zero vector
        virtual Vec2I <span style="color:#0053ff;font-weight:700">GetWindowPosition</span>() const;

        // Sets application window caption. On mobiles/tablets has no effect, just ignoring
        virtual void <span style="color:#0053ff;font-weight:700">SetWindowCaption</span>(const String&amp; caption);

        // Returns application window caption. On mobiles/tablets returns empty string
        virtual String <span style="color:#0053ff;font-weight:700">GetWindowCaption</span>() const;

        // Sets inside content size
        virtual void <span style="color:#0053ff;font-weight:700">SetContentSize</span>(const Vec2I&amp; size);

        // Returns inside content size
        virtual Vec2I <span style="color:#0053ff;font-weight:700">GetContentSize</span>() const;

        // Returns device screen resolution
        virtual Vec2I <span style="color:#0053ff;font-weight:700">GetScreenResolution</span>() const;

    protected:
        Ptr&lt;Assets>        mAssets;        // Assets
        Ptr&lt;EventSystem>   mEventSystem;   // Events processing system
        Ptr&lt;FileSystem>    mFileSystem;    // File system
        Ptr&lt;Input>         mInput;         // While application user input message
        Ptr&lt;LogStream>     mLog;           // Log stream with id "app", using only for application messages
        Ptr&lt;ProjectConfig> mProjectConfig; // Project config
        Ptr&lt;Render>        mRender;        // Graphics render
        Ptr&lt;Time>          mTime;          // Time utilities
        Ptr&lt;Timer>         mTimer;         // Timer for detecting delta time for update
        Ptr&lt;UIManager>     mUIManager;     // UI manager

    protected:
        // Called on updating
        virtual void <span style="color:#0053ff;font-weight:700">OnUpdate</span>(float dt);

        // Called on drawing
        virtual void <span style="color:#0053ff;font-weight:700">OnDraw</span>();

        // Calls when application activated
        virtual void <span style="color:#0053ff;font-weight:700">OnActivated</span>();

        // Calls when application deactivated
        virtual void <span style="color:#0053ff;font-weight:700">OnDeactivated</span>();

        // Calls when application is starting
        virtual void <span style="color:#0053ff;font-weight:700">OnStarted</span>();

        // Calls when application is closing
        virtual void <span style="color:#0053ff;font-weight:700">OnClosing</span>();

        // Calls when application window resized. Ignoring on mobiles/tablets
        virtual void <span style="color:#0053ff;font-weight:700">OnResizing</span>();

        // Calls when application window moved. Ignoring on mobiles/tablets
        virtual void <span style="color:#0053ff;font-weight:700">OnMoved</span>();

        // Initializing all systems and log. Call it when creating applications
        void <span style="color:#0053ff;font-weight:700">InitalizeSystems</span>();

        // Deinitializing systems
        void <span style="color:#0053ff;font-weight:700">DeinitializeSystems</span>();

        // Processing frame update, drawing and input messages
        void <span style="color:#0053ff;font-weight:700">ProcessFrame</span>();

        // Initializes properties
        void <span style="color:#0053ff;font-weight:700">InitializeProperties</span>();

        friend class WndProcFunc;
    };
</pre>