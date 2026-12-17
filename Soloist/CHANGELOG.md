# Soloist Changelog

## Release v2.0.0

### [fix] Follow the Windows default audio output

Soloist now follows changes to the Windows default audio output during playback when no device is selected with `--audio-device`.

### [change] Require Spotify Premium for single-track mode

Single-track mode is now limited to accounts with Premium playback capabilities.

### [fix] Exit single-track mode on local deactivation

The WebSocket `deactivate` command now exits Soloist during single-track playback.

### [fix] Keep local commands within single-track playback

Single-track mode rejects local commands that enqueue items or start another
playback session.

## Release v1.4.0

### [add] Save an API key for future runs

Use `soloist setup-api-key` to save a key from stdin without displaying it.
Soloist uses the stored key when `--api-key` is absent.

### [fix] Prevent a startup crash on Windows with many network addresses

Fixed a startup crash on Windows systems with more than eight IPv4 addresses.

### [add] Select audio output with --audio-device

Added `--audio-device` and deprecated `--pipewire-device` on Linux.

## Release v1.3.10

## Release v1.3.9

## Release v1.3.8

### [add] Add verbose logging

Use the `--verbose` option to show all logs for troubleshooting.

### [add] Include the changelog in release packages

Soloist release packages now include this changelog alongside the executable and
third-party licenses.
