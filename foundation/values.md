# Values — Primitive Tokens

## Overview

This document describes the primitive numeric tokens used as the lowest layer of the design token system.
Each token name equals its numeric value. These tokens have no semantic meaning by themselves and are only used as a base for alias and semantic tokens.

## Token List and Principles

Primitive tokens are defined as raw numeric values with no semantic meaning. Each token name equals its value and serves only as a base for building higher token layers.

```text
[0]  = 0
[2]  = 2
[4]  = 4
[8]  = 8
[12] = 12
[16] = 16
[20] = 20
[24] = 24
[32] = 32
[40] = 40
[48] = 48
[64] = 64

## Principles

Primitive tokens follow three core rules: Token name equals its value (example: [8] = 8).
No semantic meaning at this layer — no names like sm, md, lg, only raw numeric values.
Used exclusively as a base for higher token layers, including alias tokens (spacing, radius, typography, colors, shadows, etc.) and semantic tokens (button padding, card spacing, layout roles, etc.).
