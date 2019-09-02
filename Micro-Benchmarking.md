Micro-benchmarks are recording observables that measure resource usage of the whole program for a specific time. These measurements are then associated with the subsystem that was observed at that time. Caveat: if the executable under observation runs on a multiprocessor computer where more than one parallel thread executes at the same time, it becomes difficult to associate resource usage to a single function. Even more so, as Haskell’s thread do not map directly to operating system threads. So the expressiveness of our approach is only valid statistically when a large number of observables have been captured.

## Counters
The framework provides access to the following O/S counters (defined in [ObservableInstance](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/iohk-monitoring/src/Cardano/BM/Data/Observable.lhs)) on Linux:  
• monotonic clock  
• CPU or total time (/proc/<pid >/stat)  
• memory allocation (/proc/<pid >/statm)  
• network bytes received/sent (/proc/<pid >/net/netstat)  
• disk input/output (/proc/<pid >/io)  

On all platforms, access is provided to the RTS counters.

## Implementing micro-benchmarks
### Capturing observables in a _STM_ evaluation
In a micro-benchmark we capture operating system counters over an _STM_ evaluation or a function, before and afterwards. Then, we compute the difference between the two and report all three measurements via a Trace to the logging system. Here we refer to the example that can be found in complex example.

```hs
STM.bracketObserveIO trace "observeSTM" (stmAction args)
```

The capturing of _STM_ actions is defined in [Cardano.BM.Observer.STM](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/iohk-monitoring/src/Cardano/BM/Observer/STM.lhs). The function
`STM.bracketObserveIO` has type:  

```hs
bracketObserveIO :: Configuration → Trace IO a → Severity → Text → STM.STM t → IO t
```

It accepts a _Trace_ to which it logs, adds a name to the context name and enters this with a _SubTrace_, and finally the STM action which will be evaluated. Because this evaluation can be retried, we cannot pass to it a _Trace_ to which it could log directly. A variant of this function `bracketObserveLogIO` also captures log items in its result, which then are threaded through the Trace.  

### Capturing observables in _IO_
Capturing observables for a function evaluation in _IO_, the type of `bracketObserveIO` (defined in [Cardano.BM.Observer.Monadic](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/iohk-monitoring/src/Cardano/BM/Observer/Monadic.lhs)) is:  

```hs
bracketObserveIO :: Configuration → Trace IO a → Severity → Text → IO t → IO t
```

It accepts a _Trace_ to which it logs items, adds a name to the context name and enters this with a _SubTrace_, and then the _IO_ action which will be evaluated.

### example of `bracketObserveIO`

```hs
bracketObserveIO trace "observeDownload" $ do
    license ← openURI "http://www.gnu.org/licenses/gpl.txt"
    case license of
       Right bs → logInfo trace $ pack $ BS8.unpack bs
       Left e → logError trace $ "failed to download; error: " ++ (show e)
    pure ()
```
Counters are evaluated before the evaluation and afterwards. We trace these as log items _ObserveOpen_ and _ObserveClose_, as well as the difference with type _ObserveDiff_.

## Configuration of mu-benchmarks
Observed _STM_ actions or _IO_ functions enter a new named context with a _SubTrace_. Thus, they need a configuration of the behaviour of this _SubTrace_ in the new context. We can define this in the configuration for our example:  

```hs
CM.setSubTrace c "complex.observeDownload" (Just $ ObservableTrace [NetStats,IOStats])
```

This enables the capturing of network and I/O stats from the operating system. Other observables are implemented in [Cardano.BM.Data.Observable](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/iohk-monitoring/src/Cardano/BM/Data/Observable.lhs).  
Captured observables need to be routed to backends. In our example we configure:  

```hs
CM.setBackends c "complex.observeIO" (Just [AggregationBK])
```

to direct observables from named context "complex.observeIO" to the _Aggregation_ backend.