An Apache-style access log is at /app/access.log. Parse it and write a JSON summary to /app/report.json (a single JSON object). Do not modify /app/access.log.

The report must contain exactly these three keys:

1. "total_requests": the number of non-empty lines in the log (each line is one request).
2. "unique_ips": the count of distinct client IP addresses (the first whitespace-separated field on each line).
3. "top_path": the request path (the path in the quoted request line, e.g. "GET /index.html HTTP/1.1" -> "/index.html") that appears most often.

You have 120 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
