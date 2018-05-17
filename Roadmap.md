# Roadmap

*Here is collection of features, issues or modules, which we consider to implement*

## 0. Cover existing code by unit and integration tests to not break something

   __HowNow__: A few mixed unit-integration tests for some classes.  
   __WhatWanted__: Full covered, clear divided into unit and integration tests for all critical classes.  

## 1. Put all schedule-related rules in the same place

   __HowNow__: There are collection of rules ("Buisness logic for concrete schedule system") in ScheduleBot.AspHost.Startup class and Magic Parser has it's own set of rules. Such kind of rules system is hard to maintaince  
   __WhatWanted__: Single endpoint for all rules, modules working with rules as parameters from the outside.  

## 2.  HTTP(S) API

   __HowNow__: Not implemented  
   __WhatWanted__: API allowing get schedule for specific (*id or name?*):  

* group
* user
* Impl tg auth here?

__PossibleIssues__: obtain https cert, swagger xml-doc configuration.

## 3.  Migrate from XML to Database

   __HowNow__: Users stored in XML, Schedules are in memory  
   __WhatWanted__: provide data access layer, to store users, groups and schedules. ID's for entities already required. DB options:  

* Postgres (not mssql because it's not linux-friendly), classic SQL database + EF good provider.
* MongoDB, ambicious NOSQL, fast, good for schedules keeping. Very poor tools set.

## 4.  Web app

   __HowNow__: Not implemented  
   __WhatWanted__: Simple SPA with modern frontend-framework  