This document outlines the testing setup for the LibrosaTS implementation in the Beats platform.

## Overview

The testing framework uses Jest with TypeScript support. It provides a comprehensive way to test the audio processing functionality in a browser-like environment.

## Setup

The testing environment includes:

1. **Jest**: JavaScript testing framework
2. **ts-jest**: TypeScript support for Jest
3. **jest-environment-jsdom**: Browser-like environment for tests
4. **Test fixtures**: Sample audio files for testing

## Running Tests

To run tests, use the following npm scripts:

```bash
# Run all LibrosaTS tests
npm test

# Run tests in watch mode (for development)
npm run test:watch

# Run tests with coverage report
npm run test:coverage
```

## Test Structure

Tests are organized by component:

- `src/beats/frontend/audio/__tests__/LibrosaTS.test.ts` - Tests for core LibrosaTS functions
- `src/beats/frontend/audio/__tests__/LibrosaUtils.test.ts` - Tests for utility functions
- `src/beats/frontend/audio/__tests__/LibrosaAnalyzer.test.ts` - Tests for the analyzer bridge
- `src/beats/backend/__tests__/enhancedLoopAnalysis.test.ts` - Tests for backend integration

## Test Fixtures

Sample audio files for testing are located in:

```
src/beats/frontend/audio/__tests__/fixtures/
```

The `generateTestAudio.js` script can be used to generate test audio files with specific parameters.

## Browser Compatibility

The testing framework uses JSDOM to simulate a browser environment, including:

- AudioContext and related Web Audio API interfaces
- File API and related interfaces
- URL handling

## Adding New Tests

When adding new tests:

1. Create test files in the appropriate `__tests__` directory
2. Import from `@jest/globals` for Jest functionality
3. Use the existing fixtures or create new ones as needed
4. Follow the pattern of other tests for consistency

## Mocking

The testing framework provides mocks for:

- Web Audio API (AudioContext, OfflineAudioContext)
- File API (FileReader, File)
- Node.js fs module

## Test Coverage

Test coverage reports show which parts of the code are covered by tests. The goal is to maintain high coverage for critical audio processing functions.

## CI Pipeline

A continuous integration pipeline will be set up to run tests automatically on code changes. This will ensure that the LibrosaTS implementation remains functional as the codebase evolves.