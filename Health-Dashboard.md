# Health Dashboard

The Health Dashboard provides an at-a-glance system health overview for your D1 databases, including backup coverage, job failures, and replication status.

## Overview

The Health Dashboard displays:

- 🏥 **Health Score** - 0-100 score calculated from system issues
- 📊 **Database Count** - Total databases and replication-enabled count
- 💾 **Total Storage** - Combined storage across all databases
- ☁️ **Backup Health** - Scheduled, enabled, and failed backup counts
- ⏱️ **Recent Jobs** - Jobs in last 24h/7d with failure tracking
- ⚠️ **Alerts** - Low backup coverage, failed backups, replication status

## Accessing the Dashboard

1. Click the **Health** tab in the main navigation (between Metrics and Webhooks)
2. View the health score banner and summary cards
3. Scroll to see detail sections for issues requiring attention

## Dashboard Components

### Health Score Banner

A calculated score (0-100) based on system issues:

| Score | Label           | Meaning                    |
| ----- | --------------- | -------------------------- |
| 100   | Healthy         | No issues detected         |
| 75    | Good            | 1 minor issue              |
| 50    | Fair            | 2 issues                   |
| 25    | Needs Attention | 3+ issues requiring action |

**Issues counted:**

- Databases without scheduled backups
- Failed backups
- Failed jobs in last 24 hours
- Orphaned R2 backups
- Majority of databases without replication

### Summary Cards

Four cards at the top provide key metrics:

| Card                  | Description                                              |
| --------------------- | -------------------------------------------------------- |
| **Databases**         | Total count and replication-enabled count                |
| **Total Storage**     | Sum of all database file sizes with per-database average |
| **Scheduled Backups** | Configured vs enabled count, with failure count          |
| **Recent Jobs**       | Jobs in last 24h with 7-day total and failure count      |

### Low Backup Coverage Section

Lists databases without scheduled backups:

- Database name and ID
- Whether a scheduled backup exists
- Days since last backup (if any)
- Limited to 10 entries for UI clarity

### Failed Backups Section

Displays backup schedules that last failed:

- Database name
- Schedule ID
- Failure timestamp
- Job ID (if available)

### Replication Status Section

Shows databases without read replication enabled:

- Database name
- Current replication mode (`disabled`)
- Summary count of replicated vs total databases

### System Status Overview

Quick status indicators showing:

- Backup configuration (enabled/scheduled)
- Databases without backup coverage
- Orphaned R2 backups
- Failed jobs (24h)
- Replication count

## Caching

The Health Dashboard uses client-side caching for performance:

- **Cache Duration**: 2 minutes
- **Refresh**: Click the Refresh button to bypass cache

The 2-minute TTL matches the Metrics Dashboard for consistency.

## API Reference

### Get Health Summary

```http
GET /api/health
```

**Response:**

```json
{
  "databases": {
    "total": 8,
    "withReplication": 3
  },
  "storage": {
    "totalBytes": 52428800,
    "avgPerDatabase": 6553600
  },
  "backups": {
    "scheduled": 5,
    "enabled": 4,
    "lastFailedCount": 1,
    "orphanedCount": 2
  },
  "recentJobs": {
    "last24h": 18,
    "last7d": 95,
    "failedLast24h": 1
  },
  "lowBackupDatabases": [...],
  "failedBackups": [...],
  "replicationDisabled": [...]
}
```

## Best Practices

### Regular Monitoring

- Check the Health Dashboard daily for production environments
- Address any issues flagged in the detail sections
- Set up [[Webhooks]] for job failure notifications

### Backup Coverage

- Ensure all production databases have scheduled backups
- Investigate failed backups promptly
- Clean up orphaned backups from deleted databases

### Replication

- Enable read replication for latency-sensitive databases
- Consider replication for global user bases

## Troubleshooting

### "Failed to get health summary"

**Causes:**

- Missing database tables (jobs, scheduled_backups)
- Network connectivity issue

**Solutions:**

1. Apply pending migrations via the upgrade banner
2. Refresh the page

### Missing Data

**Causes:**

- Tables not created yet (new installation)
- R2 bucket not configured

**Solutions:**

1. Check migration status
2. Verify R2 configuration in wrangler.toml

## Related Documentation

- **[[Metrics Dashboard]]** - Query analytics and latency trends
- **[[Scheduled Backups]]** - Configure automated backups
- **[[R2 Backup Restore]]** - Manual backup and restore
- **[[Job History]]** - View all job executions
- **[[Read Replication]]** - Global read replicas

---

**Need Help?** See [[Troubleshooting]] or [open an issue](https://github.com/neverinfamous/d1-manager/issues).
