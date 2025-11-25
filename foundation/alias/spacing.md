# Spacing Alias Tokens — layoutspace

## Overview

This document describes alias tokens for spacing in Auto Layout. Alias tokens are built on top of primitive values and define layout roles such as horizontal and vertical gaps and paddings. These tokens do not store raw numbers; instead, they reference primitive tokens and express layout meaning.

## Token Types and Directions

Auto Layout supports two types of spacing — Gap and Padding — and each of them has two directions: horizontal (x) and vertical (y). For consistency with development terminology, spacing tokens follow a clear naming pattern:

gap-x  
gap-y  
padding-x  
padding-y

## Scale and Structure

All spacing groups use the same size scale: none, xxs, xs, sm, md, lg, xl, 2xl, 3xl, 4xl, 5xl, 6xl. This scale allows designers and developers to use meaningful spacing tokens instead of arbitrary numeric values. Larger sizes (7xl–10xl) can be added later if needed.

## Mapping to Primitive Values (example: gap-x)

Alias spacing tokens reference primitive tokens directly. Example mapping:

gap-x-none = [0]  
gap-x-xxs  = [2]  
gap-x-xs   = [4]  
gap-x-sm   = [8]  
gap-x-md   = [12]  
gap-x-lg   = [16]  
gap-x-xl   = [20]  
gap-x-2xl  = [24]  
gap-x-3xl  = [32]  
gap-x-4xl  = [40]  
gap-x-5xl  = [48]  
gap-x-6xl  = [64]

The same scale applies to gap-y, padding-x, and padding-y.

## Purpose

Spacing alias tokens create a stable layer between primitive values and semantic component tokens. They define layout meaning (gap, padding, direction, scale) independently from specific components and serve as the foundation for semantic spacing such as button padding, card spacing, form gaps, and modal content spacing.
