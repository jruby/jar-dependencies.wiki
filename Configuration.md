the capital name is for the environment like ```ENV['JARS_VERBOSE']='true'``` the lowercase version is for java system properties ```ENV_JAVA['jars.debug'] = 'true' or ```java.lang.System.setProperty( 'jars.quiet', 'true' )```

### JARS_VERBOSE - jars.verbose

default: false

some more output

### JARS_DEBUG - jars.debug

default: false

loads of extra output

### JARS_QUIET - jars.quiet

default: false

no more warning on conflicts</td>

### JARS_VENDOR - jars.vendor

default:
* true if jar-dependencies is development
* false if jar-dependencies is runtime

vendors transitive jar-dependencies inside the gem while installing the gem.

### JARS_LOCK - jars.lock

default: Jars.lock

lockfile to use. on the first require all jars from this lockfile get required/loaded. it assumes that all the jars a resolved and can be found on the $LOAD_PATH or on Jars.home.

### JARS_RESOLVE - jars.resolve

default: false

resolve the jar dependencies as given in Jars.lock.

### JARS_HOME - jars.home

default: local maven repository as configured with maven

this is the place where the jars get cached.

### JARS_MAVEN_SETTINGS - jars.maven.settings

default: $HOME/.m2/settings.xml

along the local maven repository you can configure mirrors, proxy and access credentials for the same and more.

### JARS_LOCAL_MAVEN_REPO - jars.local.maven.repo

default: local maven repository as configured with maven

can be any directory and is a cache for downloaded jars file via maven. default is to share this cache with maven itself. basically used for testing to separate the cache from Jars.home where jars are lookup for loading/requiring them.

### JARS_SKIP - jars.skip

defaukt: false

skip the post_install hook of rubygems, i.e. skip any action on jar-dependencies during the installation of gems.

## proxy settings

beside the maven settings jar-dependencies obeys the proxy settings from rubygems config which takes priority to the one from the maven settings.

## some pointers to maven settings

* [guide-mirror-settings](http://maven.apache.org/guides/mini/guide-mirror-settings.html)
* [guide-proxies](http://maven.apache.org/guides/mini/guide-proxies.html)
* [guide-deployment-security-settings](http://maven.apache.org/guides/mini/guide-deployment-security-settings.html)
