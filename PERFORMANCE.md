| Command | Mean Wall Time [ms] | Change | Factor |
|:---|---:|---:|:---|
| `echo '[1, [2], [[3]]]' \| jq 'flatten'` | 2.5 ± 0.2 |  |  |
| `echo '[1, [2], [[3]]]' \| jql '..'` | 2.5 ± 0.7 | -0.5% |  |

| Command | Mean Wall Time [ms] | Change | Factor |
|:---|---:|---:|:---|
| `echo '[1, 2, 3]' \| jq '.[0]'` | 2.5 ± 0.3 |  |  |
| `echo '[1, 2, 3]' \| jql '[0]'` | 2.5 ± 0.6 | -0.1% |  |

| Command | Mean Wall Time [ms] | Change | Factor |
|:---|---:|---:|:---|
| `echo '{ "foo": "bar" }' \| jq '.foo'` | 2.5 ± 0.3 |  |  |
| `echo '{ "foo": "bar" }' \| jql '"foo"'` | 2.3 ± 0.6 | -5.5% |  |

| Command | Mean Wall Time [ms] | Change | Factor |
|:---|---:|---:|:---|
| `cat /home/runner/work/jql/jql/performance_tmp/large.json \| jq -r '[.[] \| {name: .name, url: .url, language: .language, stargazers_count: .stargazers_count, watchers_count: .watchers_count}]' > /dev/null` | 834.2 ± 24.1 |  |  |
| `cat /home/runner/work/jql/jql/performance_tmp/large.json \| jql '\|>{"name", "url", "language", "stargazers_count", "watchers_count"}' > /dev/null` | 95.7 ± 3.9 | -88.5% | (8.7x faster) |

| Command | Mean Wall Time [ms] | Change | Factor |
|:---|---:|---:|:---|
| `cat /home/runner/work/jql/jql/performance_tmp/multi.json \| jq -r '[.[] \| {name: .name, url: .url, language: .language, stargazers_count: .stargazers_count, watchers_count: .watchers_count}]' > /dev/null` | 735.9 ± 27.3 |  |  |
| `cat /home/runner/work/jql/jql/performance_tmp/multi.json \| jql '\|>{"name", "url", "language", "stargazers_count", "watchers_count"}' > /dev/null` | 106.8 ± 4.4 | -85.5% | (6.9x faster) |

