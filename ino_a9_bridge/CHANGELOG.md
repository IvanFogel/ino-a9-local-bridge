# 0.4.4

- Correct the SDK prefix example and explain the prerequisites for local
  setup. The original cameras are retired. Testing is now software-only.
- Reject blank credentials and copied placeholders before starting any
  camera connections. The standalone bridge can check a configuration
  offline with `--check-config`.
- Report the last recognized video codec when a stream times out after
  receiving H.264, H.265 or MPEG instead of the required MJPEG.

# 0.4.3

- Close video, preview and audio HTTP responses after 15 seconds without media,
  releasing request threads left behind by disconnected/retrying readers.
- Bound HTTP socket reads and writes so stalled clients cannot retain handlers
  indefinitely.
- Add an internal HTTP health URL for Home Assistant's enabled Watchdog to
  detect an unresponsive bridge even while go2rtc and the container still run.
