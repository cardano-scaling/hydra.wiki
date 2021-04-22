# Error Handling in Haskell

## References

* [Michael Snoyman's](https://www.fpcomplete.com/blog/2016/11/exceptions-best-practices-haskell/) _Exception Best Practices_,
* [Matt Parson's posts](https://www.parsonsmatt.org/2017/10/11/type_safety_back_and_forth.html) _Type Safety Back and Forth_,
* [Mark Karpov's article](https://markkarpov.com/tutorial/exceptions.html#motivation-for-exceptions) on exceptions,
* [Edward Yang's](http://blog.ezyang.com/2011/08/8-ways-to-report-errors-in-haskell-revisited/) _8 Ways to report errors revisited_,
* which is based on [Eric Kidd's](http://www.randomhacks.net.s3-website-us-east-1.amazonaws.com/2007/03/10/haskell-8-ways-to-report-errors/) _8 ways to report errors in Haskell_.

Some notes on E.Yang's article:

> canonicalizing errors that the libraries you are interoperating is a good thing: it makes you think about what information you care about and how you want to present it to the user. You can always create a MyParsecError constructor which takes the parsec error verbatim, but for a really good user experience you should be considering each case individually.

> Make sure you do use throwIO and not throw if you are in the IO monad, since the former guarantees ordering; the latter, not necessarily.

There is a _Checked exceptions_ library: http://hackage.haskell.org/package/control-monad-exception

## Comments on Proposal

> Try to avoid errors in the first place "by design", e.g. using smaller type like Natural or NonEmpty lists (Source)
> Avoid error and it's derivates at all cost! Add a huge comment if you still need to use it.

All (pure) functions _must_ be _total_ so there's  no use for `error` or `panic` except as a placeholder or [Test Double](https://martinfowler.com/bliki/TestDouble.html) to remind one there's more test to write. The only reason why one would use `panic` in production code is to satisfy the completeness checker of the compiler even though we _know_ some case is impossible. In this case, it's then better to use `Data.Void.absurd` as explained in [this post](https://www.fpcomplete.com/blog/2017/07/to-void-or-to-void/)

```
bar :: IO a
bar = threadDelay 1_000_000 >> bar

foo :: Int -> IO Int
foo x = pure (2 * x)

run :: Int -> IO ()
run x = do
  result <- race bar (foo x)
  case result of
    Left void_ -> absurd void_ -- there is no way `bar` can complete before `foo`
    Right a -> print a
```

> Use `Either e a` for expected errors (or even `Maybe` if there is only one error case) or `m (Either e a)` in monadic code

Also, make sure `e` is a proper error type with relevant information, possibly even an `instance  Exception MyError`. And have
`ToJSON` and `FromJSON` instances to be able to shove the error's information in a properly formatted log trace.

> Heavily monadic code may use `ExceptT e m`, but we want to avoid `ExceptT e IO` and thus also in `MonadIO m` situations

Simply rule out the use of `ExceptT`:

* It's inefficient
* It makes code more complicated
* It does add any form of safety as the undelrying `IO`s can still throw exceptions anyhow

> Add documentation about what additional exceptions may be thrown (and when) by a function.

Could make use of [checked exceptions](http://hackage.haskell.org/package/control-monad-exception) package here?

> Use [safe-exceptions](https://hackage.haskell.org/package/safe-exceptions) to avoid confusion of synchronous and asynchronous exceptions.
> Use `bracket` from `safe-exceptions` or [ResourceT](https://hackage.haskell.org/package/resourcet) for resource management in presence of exceptions.
