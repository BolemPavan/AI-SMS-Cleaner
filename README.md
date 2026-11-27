# AI SMS Cleaner

An AI-powered Android application that identifies unwanted promotional and spam SMS while protecting important messages such as OTPs, banking alerts, personal messages, and delivery notifications.

## Problem Statement
Users receive large volumes of unwanted promotional SMS, making it difficult to identify and prioritize important communications.

## Solution
AI SMS Cleaner uses AI-based message classification and automated workflows to distinguish unwanted messages from important communications.

## Key Features
- Automatic incoming SMS detection
- AI-powered SMS classification
- KEEP / DELETE decision workflow
- Protection rules for OTPs and banking messages
- SMS activity and classification history
- Explainable AI decisions
- Message restoration and user controls

## Architecture
Incoming SMS → Android Application → n8n Webhook → Google Gemini Classification → KEEP / DELETE Decision

## Technology Stack
- Kotlin
- Android Studio
- Jetpack Compose
- Android SDK
- n8n
- Google Gemini
- REST APIs
- Google Stitch

## UI/UX Prototype
Designed using Google Stitch.

## Project Status
Functional prototype under development.

**Note:** This is a portfolio prototype, not a commercially released application.
