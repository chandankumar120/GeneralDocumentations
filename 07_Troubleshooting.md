# Troubleshooting

## Logs

```bash
tail -f logfile.log
tail -100 logfile.log
```

## macOS Logs

```bash
log stream
log stream --level debug
log show --last 1h
```

## System

```bash
htop
top
df -h
```

## Processes

```bash
ps aux
kill -9 PID
```

## Services

```bash
brew services list
```

## Nginx

```bash
nginx -t
brew services restart nginx
```

## Ports

```bash
lsof -i :80
lsof -i :443
```