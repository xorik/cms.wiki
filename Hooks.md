## Hooks
###All pages
#### init
    DB::init                   90       Connect to MySQL DB
    Session::init              100      Load session data


#### shutdown
    Session::save              900       Store session data
