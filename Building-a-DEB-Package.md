
Welcome to the Modern-IPTV-Player wiki!
## Building from Source

### Building a DEB Package

To build a DEB package for Debian-based distributions:

1. Make sure you have the required build dependencies:
   ```
   sudo apt install python3 python3-pip dpkg build-essential
   ```

2. Run the build script:
   ```
   ./linux_build.sh
   ```
   
   Or with a specific version:
   ```
   ./linux_build.sh 1.1.0
   ```

3. The DEB package will be created in the `dist` directory

## Troubleshooting

### VLC Issues

If you encounter issues with VLC:

1. Make sure the correct version of VLC is installed:
   ```
   vlc --version
   ```

2. Try setting the VLC path manually:
   ```
   python3 force_vlc_path.py
   ```

### Audio/Video Issues

If channels don't play or you experience audio/video issues:

1. Install additional codecs:
   ```
   # On Debian/Ubuntu:
   sudo apt install vlc-plugin-access-extra vlc-plugin-video-output
   ```

2. Check your firewall settings to ensure the application can access the internet

### Application Crashes

If the application crashes:

1. Try running from the terminal to see error messages:
   ```
   modern-iptv-player
   ```

2. Check if all dependencies are properly installed:
   ```
   pip3 list | grep -E 'PyQt6|requests|chardet|python-vlc'
   ```

3. Update all packages:
   ```
   pip3 install --user --upgrade PyQt6 requests chardet python-vlc
   ```

For further assistance, please file an issue on our GitHub repository.

