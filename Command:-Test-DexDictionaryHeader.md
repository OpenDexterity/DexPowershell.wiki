# Synopsis

Checks to see if the specified file is a valid Dexterity dictionary from its header.

# Usage

* With path flag: `Test-DexDictionaryHeader -Path "C:\Path\To\Dictionary.dic"`
* With no flag: `Test-DexDictionaryHeader "C:\Path\To\Dictionary.dic"`

# Pipeline Inputs

(String) Valid path to dictionary file. Wildcards not accepted.

# Outputs

(Boolean) True = valid header, false = not valid header

# Parameters

* `-Path` - (required) Path to the dictionary file.