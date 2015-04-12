<table>
  <tr>
    <td>ENV</td>
    <td>java system property</td>
    <td>default value</td>
    <td>comment</td>
  </tr>
  <tr>
    <td>JARS_VERBOSE</td>
    <td>jars.verbose</td>
    <td>false</false>
    <td>some more output</td>
  </tr>
  <tr>
    <td>JARS_DEBUG</td>
    <td>jars.debug</td>
    <td>false</false>
    <td>loads of extra output</td>
  </tr>
  <tr>
    <td>JARS_QUIET</td>
    <td>jars.quiet</td>
    <td>false</false>
    <td>no more warning on conflicts</td>
  </tr>
  <tr>
    <td>JARS_VENDOR</td>
    <td>jars.vendor</td>
    <td>true if jar-dependencies is development<br/>
    false if jar-dependencies is runtime</td>
    <td>vendors transitive jar-dependencies inside
        the gem while installing the gem.</td>
  </tr>
  <tr>
    <td>JARS_LOCK</td>
    <td>jars.lock</td>
    <td>Jars.lock</false>
    <td>lockfile to use. on the first require all jars from this lockfile
    get required/loaded. it assumes that all the jars a resolved and
    can be found on the $LOAD_PATH or on Jars.home</td>
  </tr>
  <tr>
    <td>JARS_RESOLVE</td>
    <td>jars.resolve</td>
    <td>false</false>
    <td>resolve the jar dependencies as given in Jars.lock.</td>
  </tr>
  <tr>
    <td>JARS_HOME</td>
    <td>jars.home</td>
    <td>{local maven repository as configured with maven}</td>
    <td>this is the place where the jars get cached.</td>
  </tr>
  <tr>
    <td>JARS_MAVEN_SETTINGS</td>
    <td>jars.maven.settings</td>
    <td>$HOME/.m2/settings.xml</false>
    <td>along the local maven repository you can configure mirrors, proxy and access credentials for the same and more.</td>
  </tr>
  <tr>
    <td>JARS_LOCAL_MAVEN_REPO</td>
    <td>jars.local.maven.repo</td>
    <td>{local maven repository as configured with maven}</td>
    <td>can be any directory and is a cache for downloaded jars file via maven. default is to share this cache with maven itself. basically used for testing to separate the cache from Jars.home where jars are lookup for loading/requiring them.</td>
  </tr>
  <tr>
    <td>JARS_SKIP</td>
    <td>jars.skip</td>
    <td>false</td>
    <td>skip the post_install hook of rubygems, i.e. skip any action on jar-dependencies during the installation of gems.</td>
  </tr>
</table>

## proxy settings

beside the maven settings jar-dependencies obeys the proxy settings from rubygems config which takes priority to the one from the maven settings.

## some pointers to maven settings

* [guide-mirror-settings](http://maven.apache.org/guides/mini/guide-mirror-settings.html)
* [guide-proxies](http://maven.apache.org/guides/mini/guide-proxies.html)
* [guide-deployment-security-settings](http://maven.apache.org/guides/mini/guide-deployment-security-settings.html)

