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
