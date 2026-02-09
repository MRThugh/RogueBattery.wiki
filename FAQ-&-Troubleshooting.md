

# FAQ & Troubleshooting

**Q: No temperature shown?**  
A: Some Android devices block temp access – percentage & charging still work.

**Q: Notifications not working?**  
A: Check Termux settings > Notifications > Allow. Also Termux:API permissions.

**Q: termux-battery-status command not found?**  
A: Install `termux-api` package + Termux:API app.

**Q: Logs not saving?**  
A: Run `termux-setup-storage` first.

**Q: Can I run in background?**  
A: Not yet – planned for v2.0. For now, use `nohup ./roguebattery.sh &` (basic).