
In Oracle Cloud Infrastructure (OCI), backup policies are mainly used to automate backups for block volumes and boot volumes. These policies define how often backups happen and how long they are retained.

# # Policies

*  Bronze → Basic protection (Daily only)
*  Silver → Balanced (Daily + Weekly)
*  Gold → Maximum protection (Hourly + Daily + Weekly)
*  Custom → Your rules (Flexible)

| Feature / Policy | Bronze | Silver | Gold | Custom |
|-----------------|--------|--------|------|--------|
| Backup Frequency | Daily | Daily + Weekly | Hourly + Daily + Weekly | User-defined |
| Hourly Backups | No | No | Yes | Optional |
| Daily Backups | Yes | Yes | Yes | Optional |
| Weekly Backups | No | Yes | Yes | Optional |
| Monthly Backups | No | No | No | Optional |
| Retention Period | Short (~7 days) | Medium (weeks) | Long (weeks–months) | Customizable |
| Recovery Level | Basic | Moderate | High | Depends on configuration |
| RPO (Data Loss Risk) | High | Medium | Low | Custom |
| Cost | Low | Medium | High | Depends on usage |
| Best Use Case | Dev/Test | Business Applications | Critical Production | Compliance / Custom Needs |
| Flexibility | Fixed | Fixed | Fixed | Fully Flexible |
