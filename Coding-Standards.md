# Foreword

This file contains agreed-upon coding standards and best practices, as well as
proposals for changes or new standards. Also, the concept and topics are
shamelessly stolen from the [Adrestia
Wiki](https://github.com/input-output-hk/adrestia/wiki/Coding-Standards) (thanks
guys!).

Proposals are prefixed with `[PROPOSAL]` until discussed and voted on by the
Hydra team. To be accepted, a practice should be voted with majority + 1, with
neutral votes counting as positive votes.

Each proposal should start with a section justifying the standard with rational
arguments. When it makes sense, we should also provide good and bad exmaples to
make the point clearer.

# Git

## Commit message format

Here are [seven rules](https://chris.beams.io/posts/git-commit/) for great git
commit messages:

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters (soft limit)
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line and suffix with ticket number if applicable
6. Wrap the body at 72 characters (hard limit)
7. Use the body to explain what and why vs. how

> *Why*
>
> Git commit messages are our only source of **why** something was changed the
> way it was changed. So we better make the readable, concise and detailed (when
> required).

# Haskell

## Use automatic code formatting

In general, we will use a code formatting tool and enforce it's usage by CI or commit hooks. Refer to the appropriate configuration file in our repository. Any change to which tool and configuration is used shall be discussed and voted upon in the corresponding pull request. Things which are not covered by our tool of choice are also mentioned and voted on in here.

> **Why**
>
> * Focus on content and logic when writing and reviewing code
> * Avoid discussions (and bikeshedding) code format (e.g. indentation) on pull requests

## Use only a single blank line between top-level definitions

> :information_source: Should be enforced by code formatting tool (e.g. Fourmolu).

A source code file **should not** contain multiple consecutive blank lines.

Use only a **single** blank line between the following top-level definitions:
* function definitions
* data type definitions
* class definitions
* instance definitions

> *Why*
>
> * Consistency with other Haskell code.
> * Excessive vertical space increases the amount of unnecessary scrolling required to read a module.

<details>
  <summary>See Examples</summary>

```hs
-- BAD
newtype Foo = Foo Integer
    deriving (Eq, Show)



newtype Bar = Bar Integer
    deriving (Eq, Show)
```

```hs
-- GOOD
newtype Foo = Foo Integer
    deriving (Eq, Show)

newtype Bar = Bar Integer
    deriving (Eq, Show)
```

```hs
-- BAD
instance FromCBOR Block where
    fromCBOR = Block <$> decodeBlock



newtype BlockHeader = BlockHeader
    { getBlockHeader :: Primitive.BlockHeader
    } deriving Eq
```

```hs
-- GOOD
instance FromCBOR Block where
    fromCBOR = Block <$> decodeBlock

newtype BlockHeader = BlockHeader
    { getBlockHeader :: Primitive.BlockHeader
    } deriving Eq
```

</details>

## Naming record fields

* We do use short and concise names for fields in record data types.
* We use `DuplicateRecordFields` when needed to avoid conflicts.
* We use type annotations, [getField](https://hackage.haskell.org/package/base-4.14.1.0/docs/GHC-Records.html#v:getField) or [generic-lens](https://hackage.haskell.org/package/generic-lens) to disambiguate record field access.

> *Why*
>
> * Use the most suitable name for record field without restrictions.
> * This allows to derive instances for pretty-printing, serialization etc. with minimal amount of boiler-plate.
> * Avoid redundancy and errors because of it

<details>
  <summary>See Examples</summary>

```hs
-- GOOD
data Foo = Foo
  { name :: Integer
  , value :: Value
  }
```

```hs
-- BAD
data Foo = Foo
  { fooName :: Integer
  , fooValue :: Value
  }
```

```hs
-- BAD
data FooBarBaz = Foo
  { _fbbName :: Integer
  , _fbbValue :: Value
  }
```

</details>

## Avoid boolean blindness

Do not pass `Bool` as arguments to functions if it can be avoided. Alternatives are (also see examples):
* Make it two functions
* Create a `newtype` around `Bool` (We do want to avoid that as well though)
* Create a dedicated `data` type

> *Why*
>
> * Side-steps the type system and misses the opportunity to catch errors due to mixing multiple `Bool` arguments
> * Helps in documenting what's going on (we can still add documentation of course)

<details>
  <summary>See Examples</summary>

```hs
-- WORST
client :: Bool -- ^ Adding documentation is not enough
       -> IO ()
client pipelined =
  -- Naming ^ the argument is not enough
  pure ()
```

```hs
-- BAD
type IsPipelined = Bool

client :: IsPipelined -> IO ()
client pipelined =
  -- Naming ^ the argument is not enough
  pure ()
```

```hs
-- BAD
newtype IsPipelined = IsPipelined Bool

client :: IsPipelined -> IO ()
```

```hs
-- GOOD
clientSimple :: IO ()

clientPipelined :: IO ()
```


```hs
-- GOOD
data IsPipelined = Simple | Pipelined

client :: IsPipelined -> IO ()
```

</details>

## [PROPOSAL] Prefer ticked constructors in type signatures

For user-defined kinds, we want to use ticked constructors in type signatures.

> *Why*
>
> * Clearly identifies that a data-type is being promoted as kind.

<details>
  <summary>See Examples</summary>

```hs
data FireForget msg where
  StIdle :: FireForget msg
  StDone :: FireForget msg

-- BAD
fireForgetClientPeer :: Peer (FireForget msg) AsClient StIdle m a
fireForgetClientPeer = ...

-- GOOD
fireForgetClientPeer :: Peer (FireForget msg) 'AsClient 'StIdle m a
fireForgetClientPeer = ...
```

</details>

## [PROPOSAL] Use camel-case for names, including acronyms

Use camel-case for all identifiers, whether functions or types, including acronyms.

> *Why*
>
> * Not-quite-camel-case identifiers introduce irregularity in names which might hamper interoperability (eg. generating snake-case identifiers from camel-case)

<details>
  <summary>See Examples</summary>

```hs
-- BAD
data UTXO = ...

data UTxO = ...

-- GOOD
data Utxo = ...
```

</details>

## [DRAFT] Error handling

Distinguish between errors which are common and errors which are exceptional,
e.g. validating something fails "as likely" as it will not, whereas sending a
message over the network is expected to work usually. See this
[section](https://markkarpov.com/tutorial/exceptions.html#motivation-for-exceptions)
for further motivation on this separation (and a good tutorial on exceptions
overall).

Here are some condensed rules we try to follow:

* Try to avoid errors in the first place "by design", e.g. using smaller type like `Natural` or `NonEmpty` lists ([Source](https://www.parsonsmatt.org/2017/10/11/type_safety_back_and_forth.html))
* Avoid `error` and it's derivates at all cost! Add a **huge** comment if you still need to use it.
* Use `Either e a` for expected errors (or even `Maybe` if there is only one error case)
* Use `m (Either e a)` for the same reason in monadic code
* Heavily monadic code may use `ExceptT e m`, but we want to avoid `ExceptT e IO` and thus also in `MonadIO m` situations ([Source](https://www.fpcomplete.com/blog/2016/11/exceptions-best-practices-haskell/))
* Exceptional situations may be reported using `MonadThrow m` and `Exception` instances
* Add documentation about what *additional* exceptions may be thrown (and when) by a function.
* Use `safe-exceptions` to avoid confusion of synchronous and asynchronous exceptions.
* Use `bracket` or `ResourceT` for resource management in presence of exceptions.

See also [this page](./error-handling) for some discussion and more references.

> *Why*
>
> * There will be errors, we need to deal with them.
> * See the sources above

<details>
  <summary>See Examples</summary>

```hs
-- BAD
takeN :: Integer -> [a] -> [a]

-- BAD
takeN :: Integer -> [a] -> Maybe [a]

-- GOOD
takeN :: Natural -> [a] -> [a]

-- GOOD
complexAlgorithm :: Input -> Either ValidationError Output

-- GOOD
complexAlgorithm :: MonadError ValidationError m => Input -> m Output

-- BAD
complexAlgorithm :: (MonadError ValidationError m, MonadIO m) => Input -> m Output

-- BAD
myFunction :: FilePath -> ExceptT MyException IO Handle

-- BAD
myFunction :: MonadIO m => FilePath -> ExceptT MyException m Handle

-- GOOD
-- | Does throw 'MyException', when ... (and any other type of 'Exception' really)
myFunction :: (MonadThrow m, MonadIO m) => String -> m Int
```

</details>
