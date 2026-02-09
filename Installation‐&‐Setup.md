# Installation & Setup

### Step 1: Install dependencies

Run these in Termux (one time):

```bash
pkg update -y && pkg upgrade -y
pkg install termux-api jq bc -y

```

Step 2: Install Termux:API app

* Download from F-Droid (recommended): https://f-droid.org/packages/com.termux.api/
* Or Play Store
* Open the app and grant permissions: Battery stats, Notifications, etc.



Step 3: Clone & run RogueBattery
``` bash
git clone https://github.com/MRThugh/RogueBattery.git
cd RogueBattery
chmod +x roguebattery.sh
./roguebattery.sh
 ```

Step 4: Storage access (for logs)
If logs don't save:
```bash
termux-setup-storage
```

Now you're ready! Run the script and enjoy the happy colors 🎉


# Usage Guide

After running `./roguebattery.sh`, you'll see this menu:
Happy Menu:

Start happy monitoring
Show current status
View recent logs (last 20 lines)
Exit

 **1 - Start happy monitoring**  
  Continuous mode: Checks every 3 minutes, shows status, sends notifications if battery low (<25%) or hot (>42°C).  
  Stop with Ctrl+C.

- **2 - Show current status**  
  Quick view of battery % , charging, temp.

- **3 - View recent logs**  
  Shows last 20 lines from log file.

- **4 - Exit**

Notifications use vibration + sound. Logs saved in:  
`~/storage/downloads/roguebattery_happy_log.txt` and `.csv`


