JBundler does obey those jar dependencies from the gemspec of any dependent gem. it does use the [Gem-Artifact](../Gem-Artifact). they will be resolved along with all the jars/poms from the *Jarfile*. JBundler loads **all** jars into the JRubyClassloader and tells the jar-dependencies not to require any more jars, i.e. JBundler takes over the control over all the jars.

other tools like <https://github.com/torquebox/jruby-maven-plugins> will also obey those declared jars. 

the jruby-maven-plugins currently change the classloading semantic since they will add those declared jars from the gemspec in the same classloader as jruby itself which is the parent classloader of the JRubyClassloader. this can cause side-effects.

warbler does the same thing currently with JBundler jars but will change in future to maintain the same classloader semantic as a standalone application.

