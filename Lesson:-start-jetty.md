This lesson is known to work with hydra-head version 6.0.0.rc4.   
_Please update this wiki to reflect any other versions that have been tested._

# Goals
* Start and Stop Jetty (which contains Fedora and Solr)

# Explanation

# Steps

### Step 1: Start Jetty
At the project root, type 

```bash
$> rake jetty:start
```

You should see output like this:

```
Initializing jettywrapper
Starting jetty with these values: 
jetty_home: /Users/justin/hydra-demo/jetty
solr_home: /Users/justin/hydra-demo/jetty/solr
jetty_command: java -Djetty.port=8983 -Dsolr.solr.home=/Users/justin/hydra-demo/jetty/solr -Xmx256m -XX:MaxPermSize=128m -jar start.jar
Logging jettywrapper stdout to /Users/justin/hydra-demo/jetty/jettywrapper.log
Wrote pid file to /Users/justin/hydra-demo/tmp/pids/_Users_justin_hydra-demo_jetty.pid with value 8315
Waited 5 seconds for jetty to start, but it is not yet listening on port 8983. Continuing anyway.
jetty started at PID 8315
```

hydra-jetty has a fair amount of stuff in it, so it may take up to a minute to start.  You can check to see if it's started by going to [[http://localhost:8983/solr]]

### Step 2: Stop Jetty
You might have guessed this one.  In order to stop jetty, at the project root, type

```bash
$> rake jetty:stop
```

### Step 3: Start Jetty again
Before proceeding to the next step, make sure jetty is running.  If you're not sure whether it's running, go to http://localhost:8983.  If jetty is running a page will load.  If jetty is not running no page will load.

If it's not running, just use the jetty:start rake task again.

```bash
$> rake jetty:start
```

# Next Step
Go on to [[Lesson: Examine the Catalog Controller]] or return to the [[Dive into Hydra]] page.