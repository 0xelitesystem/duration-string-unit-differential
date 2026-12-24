# Duration String Unit Differential

Type a duration such as `120`, `5m` or `1M` and see how long ten named settings in jsonwebtoken, nginx, PostgreSQL, systemd, HAProxy, Docker, Prometheus, GNU timeout, Spring Boot and Elasticsearch each wait, and which ones refuse it.

**Live demo:** https://0xelitesystem.github.io/duration-string-unit-differential/

## Use

1. Type a duration, or pick one of the examples.
2. Read the summary. It groups the settings that agree.
3. Read the table for the reason behind each answer. Each row names one setting, because the same product can read durations differently in another setting.

The second table puts the common spellings (`120`, `5m`, `5min`, `1M` and so on) side by side.

### What it shows

| String | What happens |
| --- | --- |
| `120` | In jsonwebtoken, `expiresIn: "120"` is a string, so it means 120 ms. That is rounded down to whole seconds, and the token expires in the second it is issued. The number `120`, without quotes, would be 120 seconds. nginx, systemd and GNU timeout read 2 minutes. PostgreSQL, HAProxy and Spring Boot read 120 ms. Docker, Prometheus and Elasticsearch refuse it. |
| `1M` | systemd reads a month of 30.4375 days. jsonwebtoken and Spring Boot ignore case and read 1 minute. The other seven refuse it. nginx has a 30 day `M`, but only in settings kept in whole seconds, such as `ssl_session_timeout`. `proxy_read_timeout` is kept in milliseconds. |
| `1d` | One day in nine of the ten. Docker refuses it, because the Go parser has no unit above the hour. |
| `5m` | Five minutes in nine of the ten. PostgreSQL refuses it, because minutes are `min` there. |
| `1h30m` | One and a half hours in nginx, systemd, Docker and Prometheus. HAProxy reads 1 hour and drops the rest with a warning. The other five refuse it. |
| `0` | No limit in PostgreSQL, HAProxy (with a warning), GNU timeout and Spring Boot, and no automatic refresh in Elasticsearch. nginx times out at once, systemd stops the service at once, and the jsonwebtoken token is already expired. Docker and Prometheus treat it as not set and use a default. |

## Why this exists

When a timeout moves from one config file to another, the text stays the same and the length can change. Some settings refuse the string, HAProxy warns about some strings, and some accept a different length.

One real case: [auth0/node-jsonwebtoken issue 456](https://github.com/auth0/node-jsonwebtoken/issues/456). An environment variable held `86400`, meant as one day in seconds. Environment variables are strings, so the token got 86,400 ms, about 86 seconds.

Single file, no build step, no network call, MIT licensed.

## Privacy

Everything runs in your browser. Nothing you type is sent anywhere or stored, and a Content-Security-Policy in the page blocks every connection. Save the file and it works offline.

## Run locally

```
git clone https://github.com/0xelitesystem/duration-string-unit-differential.git
cd duration-string-unit-differential
```

Open `index.html` in a browser, or serve it with `python -m http.server 8000` and open `http://localhost:8000/`.

## Build

No build. One `index.html` with inline CSS and JavaScript and no dependencies.

## How it was checked

On 23 December 2026 the projects' own parser functions were run on 754 test strings, and this page gave the same answer in all 7,521 comparisons. In 1,779 of them the answer was a value, and in the rest the string was refused. Another 19 were left out because the page cannot give a fixed answer for them.

| Row | What was run |
| --- | --- |
| jsonwebtoken | `lib/timespan.js` from the main branch with the published `ms` 2.1.3, in Node.js 25.9.0 |
| Docker | `time.ParseDuration` in Go 1.27.5, the function behind the flag |
| Prometheus | `ParseDuration` from the main branch of `prometheus/common`, in Go 1.27.5 |
| Spring Boot | `DurationStyle.detectAndParse` from the main branch, in JDK 27 |
| Elasticsearch | `TimeValue.parseTimeValue` from the main branch, in JDK 27 |
| nginx, PostgreSQL, systemd, HAProxy, GNU timeout | The parser function from each project's main branch, compiled on its own with GCC 14.2 |

GNU timeout adds a rounding of less than one part in 10^15 to its number, so its values count as equal when they are that close or one nanosecond apart. The complete servers were not run.

The page carries every one of those results, plus checks of what the settings do with them and of the summary line. It repeats the whole comparison every time it loads. Open **Self test** to see the count.

### Limits

- The table shows what the parser reads, then what the setting does with 0, with negative values, and with values outside its own range. That second step was read in each project's source or documentation, not run.
- A system can still apply other limits of its own. For example, a stateless Elasticsearch cluster can refuse a refresh interval above 0 and under 5 seconds, and Prometheus refuses a scrape interval shorter than an explicit scrape timeout. `RuntimeMaxSec=` has no effect on systemd services of `Type=oneshot`.
- The text is read as one value, as if it were in quotes. In an nginx or HAProxy file, a value with spaces and no quotes becomes several arguments.
- Answers are for 64-bit builds. nginx on a 32-bit build stops at about 24.8 days.
- GNU timeout is shown with a decimal point. In a locale that writes decimals with a comma, it also reads `1,5h`.
- Rules can differ in older or newer releases.
- A few unusual inputs are marked "Not worked out", for example hexadecimal fractions, `0b1` in PostgreSQL, and numbers so large that HAProxy's own arithmetic wraps around.

## Sources

- jsonwebtoken: https://github.com/auth0/node-jsonwebtoken/blob/master/lib/timespan.js, the refusal in https://github.com/auth0/node-jsonwebtoken/blob/master/sign.js, the expiry check in https://github.com/auth0/node-jsonwebtoken/blob/master/verify.js and the units in https://github.com/vercel/ms/blob/2.1.3/index.js
- nginx: https://github.com/nginx/nginx/blob/master/src/core/ngx_parse.c, `ngx_conf_set_msec_slot` in https://github.com/nginx/nginx/blob/master/src/core/ngx_conf_file.c, the timer in https://github.com/nginx/nginx/blob/master/src/event/ngx_event_timer.c and https://nginx.org/en/docs/syntax.html
- PostgreSQL: https://github.com/postgres/postgres/blob/master/src/backend/utils/misc/guc.c and the range in https://github.com/postgres/postgres/blob/master/src/backend/utils/misc/guc_parameters.dat
- systemd: https://github.com/systemd/systemd/blob/main/src/basic/time-util.c, the setting in https://github.com/systemd/systemd/blob/main/src/core/load-fragment-gperf.gperf.in, the ignored line in https://github.com/systemd/systemd/blob/main/src/basic/log.c and the limit in https://github.com/systemd/systemd/blob/main/src/core/service.c
- HAProxy: `parse_time_err` in https://github.com/haproxy/haproxy/blob/master/src/tools.c and `proxy_parse_timeout` in https://github.com/haproxy/haproxy/blob/master/src/proxy.c
- Docker: https://github.com/golang/go/blob/master/src/time/format.go, the flag in https://github.com/docker/cli/blob/master/cli/command/container/opts.go, the minimum in https://github.com/moby/moby/blob/master/api/types/container/config.go, its check in https://github.com/moby/moby/blob/master/daemon/container.go, the interval in the image in https://github.com/moby/moby/blob/master/daemon/commit.go and the default in https://github.com/moby/moby/blob/master/daemon/health.go
- Prometheus: https://github.com/prometheus/common/blob/main/model/time.go and the default in https://github.com/prometheus/prometheus/blob/main/config/config.go
- GNU timeout: https://github.com/coreutils/coreutils/blob/master/src/timeout.c
- Spring Boot: https://github.com/spring-projects/spring-boot/blob/main/core/spring-boot/src/main/java/org/springframework/boot/convert/DurationStyle.java, the cut to whole milliseconds in https://github.com/spring-projects/spring-boot/blob/main/module/spring-boot-webmvc/src/main/java/org/springframework/boot/webmvc/autoconfigure/WebMvcAutoConfiguration.java and the meaning of 0 in https://github.com/jakartaee/servlet/blob/master/api/src/main/java/jakarta/servlet/AsyncContext.java
- Elasticsearch: https://github.com/elastic/elasticsearch/blob/main/libs/core/src/main/java/org/elasticsearch/core/TimeValue.java, the setting in https://github.com/elastic/elasticsearch/blob/main/server/src/main/java/org/elasticsearch/index/IndexSettings.java and the schedule in https://github.com/elastic/elasticsearch/blob/main/server/src/main/java/org/elasticsearch/common/util/concurrent/AbstractAsyncTask.java

## Independence

This is an independent tool, not affiliated with or endorsed by any project named here. The parsing rules were written again in JavaScript from each project's published behaviour. No code from those projects is included.

## Related

- https://github.com/0xelitesystem/size-suffix-parser-differential
- https://github.com/0xelitesystem/timestamp-format-parser-differential
- https://github.com/0xelitesystem/version-range-translator
- https://github.com/0xelitesystem/date-span-business-days

## License

MIT. Copyright (c) 2026 RBL Industries LLC.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).
