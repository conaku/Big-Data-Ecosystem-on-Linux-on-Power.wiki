* Analyze GC logs       

          1) Below java options would need to be appended to jvm settings and jobs would need to be rerun . 
             -Xcompressedrefs -Xdisableexplicitgc -Xtrace:none -Xshareclasses:none -XtlhPrefetch --Xverbosegclog:/home/ashish/jvm_gc_logs/<FILENAME> 

          2) I would like to clarify that verbosegclogs parameter would need to be run against each process . We have created a directory where the gc logs would get dumped "/home/ashish/jvm_gc_logs/" . 

          3)  Some sample settings
              "-Xms8g -Xmx8g -Xgcthreads4 -Xlp" . or "-Xmn512m -Xms1280m -Xmx1280m -Xlp"

* Heap dump analysis

          1) Creating Heap Dumps
                a) Using jmap tool get the heap details
                      jmap -heap <process-id>

                b) Find the right process-id using jvmtop and generate the heap dump
                      jmap -dump:file=DumpFile.txt <pid>

                c) Take heap dump of live objects only
                      jmap -dump:live,format=b,file=DumpFile.txt <pid>

                d) Heap Summary: 
                      jmap -heap PID
                      This command dumps the current memory usage with the division of heap space (Young Gen/Old Gen/Survivor Space) depending on the Garbage Collector used

          1) Analysing Heap Dump

                a) using jhat tool 
                       Use jhat command to analyse the Heap Dump 
                       jhat -J-d64 -J-mx16g myheap.hprof
                       jhat -port 8080 -J-mx1024m myheap.hprof

                b) Using Eclipse Memory Analysis Tool
                       -Install the Eclipse plugin for Memory Analysis

                c) Using IBM Heap Analyzer
                        java -Xmx4g -jar ha456.jar

* References

         1) IBM DeveloperWorks Article
               https://www.ibm.com/developerworks/community/groups/service/html/communityview?communityUuid=22d56091-3a7b-4497-b36e-634b51838e11

         2) GCViewer Tool
                https://github.com/chewiebug/GCViewer/wiki/Changelog

         3) IBM Heap Analyzer Tool
                https://www.ibm.com/developerworks/community/groups/service/html/communityview?communityUuid=4544bafe-c7a2-455f-9d43-eb866ea60091