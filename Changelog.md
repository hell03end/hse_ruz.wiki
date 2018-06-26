# Version History

##### v2.1.2
* env var `HSE_RUZ_ENABLE_LOGGING` -> `HSE_RUZ_ENABLE_VERBOSE_LOGGING`
* add `ruz.utils.split_schedule_by_days`
* add `date` optional param to `ruz.utils.get_formated_date` to be able to set specific date
* remove `ruz.logging`: move `@log` to `ruz.utils`

##### v2.1.1
* remove `USE_NONE_SAFE_VALUES` env var

##### v2.1.0
* update response schema
* use only debug level in logging
* `ruz.main` -> `ruz.api`
* move non-api methods to utils
* reduce imports in `__init__`
* add `ENABLE_LOGGING` env var
* simplify logging

##### v2.0.0
* simplify api usage by removing `RUZ` class
* add `find_by_string` method for simple search
* add `reset_cache` key for cached values
* update logging
* update decorators
* major refactoring
* remove `staff_of_streams` method
* remove CamelCase notation support
* remove support of python < 3.5
* other fixes and improvements

##### v1.1.0
* change URL for API v2

##### v1.0.1
* automatically choose receiver type for lecturer_id in person_lessons (and aliases)

##### v1.0.0
* automatically choose receiver type from email
* fix optional params passing
* improve docs
* add online email verification
* add person_lessons method for schedule (as in API)
* add is_student method to detect students from email address
* add ok method to check internet connection
* make verify_email method public
* explicitly declare params for main API methods (not aliases)
* remove redundant "find_text" param
* add CamelCase aliases for methods and params
* a lot of other improvements

##### v0.2.2
* add check_email method
* add EMAIL_DOMAINS to utils

##### v0.2.1
* reveal RUZ API URL

##### v0.2.0
* add schedules generator for fetching schedules for multiply emails
* add schemas for requests and responces
* add values checks for each endpoint
* improve stability

##### v0.1.0
* fix bug with docstring

##### v0.0.2rc1
* add separate method for each endpoint
* fix url creation

##### v0.0.1
* initial commit: base functionality to get requests to HSE RUZ API
