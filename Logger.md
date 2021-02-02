# Logger
> /core/Logger
### Logging system.
## Overview
Logger system designed for application feedback. You can use it for logging info about app runtime problems or debug info. It automatically saves log messages into database.
## Database stored messages
By default all messages will be stored into database for cluster debug. But if it is not necessary to store log message you can turn off database sync for selected messages.
## Message verbosity
Each message has ___verbosity___ parameter which describes the importance of the message. Log viewer can switch verbosity level. If log viewer select verbosity level that higher than message verbosity level - message will be shown.

## Options
* ___verbosity?: 1 | 2 | 3 | 4___  
  Verbosity level of the message. Used to filter log messages.
* ___disableDB?: boolean___ _= false_  
  If true, database sync is disabled. Message will not be stored in database.  

## Methods
### Logger.info
#### Specification
```typescript
Logger.info(options?: Logger.Options)(...payload: any[]);
```
#### Description
Prints log message to ___stdout___ and saves it to database.
#### Example
```typescript
Logger.info({verbosity: 1})("Hello", "Darkness", "My", "Old", "Friend");

Logger.info({verbosity: 1, disableDB: true})("Database saving is disabled");
```

### Logger.warn
#### Specification
```typescript
Logger.warn(options?: Logger.Options)(...payload: any[]);
```
#### Description
Prints warning message to ___stdout___ and saves it to database.
#### Example
```typescript
Logger.warn({verbosity: 1})("This is a warning!");

Logger.warn({verbosity: 1, disableDB: true})("Database saving is disabled");
```

### Logger.error
#### Specification
```typescript
Logger.error(options?: Logger.Options)(...payload: any[]);
```
#### Description
Prints error message to ___stdout___ and saves it to database.
#### Example
```typescript
Logger.error({verbosity: 1})("Error", new TypeError("Incorrect type!"));

Logger.error({verbosity: 1, disableDB: true})("Database saving is disabled");
```



