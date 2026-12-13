# Source layout

```
source/lib/common/server/
├── RequestHandler.js             # Abstract base class (shared with dev/app)
└── HandlerConfig.js               # Lazily instantiates an executor class on each request

source/lib/server/
├── WebServer.js
├── Router.js
├── RouteRegister.js              # Wraps handlers; maps exceptions to HTTP status codes
├── PathValidator.js              # Path-traversal protection
├── SecuredRequestHandler.js      # Base class for token-secured `/api/*` handlers
├── extensions/
│   ├── ExtensionsEnv.js            # resolves NAVI_EXTENSIONS_ENABLED / NAVI_EXTENSIONS_DIR / frontendDir
│   ├── ExtensionModuleValidator.js # validates a mounted module's descriptor array
│   └── ExtensionRoutesLoader.js    # scans backend/, imports + registers extra routes
└── handlers/
    ├── AssetsHandler.js
    ├── FrontendAssetsHandler.js     # serves a mounted frontend/*.js|css bundle
    ├── FrontendManifestHandler.js   # GET /extensions/frontend.json discovery manifest
    ├── IndexHandler.js
    ├── JobsFilter.js
    ├── LinksHandler.js
    ├── LogsHandler.js
    ├── MenuHandler.js
    ├── SettingsHandler.js
    ├── StatsHandler.js
    ├── api/
    │   ├── ApiConfigHandler.js
    │   ├── ApiEngineStartHandler.js
    │   └── ApiEngineStopHandler.js
    ├── engine/
    │   ├── EngineContinueHandler.js
    │   ├── EnginePauseHandler.js
    │   ├── EngineRestartHandler.js
    │   ├── EngineShutdownHandler.js
    │   ├── EngineStartHandler.js
    │   ├── EngineStatusHandler.js
    │   └── EngineStopHandler.js
    ├── memory/
    │   └── MemoryStatusHandler.js
    ├── emissions/
    │   └── EmissionsHandler.js
    ├── extractions/
    │   └── ExtractionsHandler.js
    └── jobs/
        ├── JobHandler.js
        ├── JobLogsHandler.js
        ├── JobRetryHandler.js
        └── JobsHandler.js
```
