tr -d '\r' < "$USERS_CSV"); then
        continue
    fi

    EMAIL="${USERNAME}@${DOMAIN}"
    DATE_ADDED="$(stat -c '%y' "$HOMEDIR" 2>/dev/null | cut -d'.' -f1)"
    [ -z "$DATE_ADDED" ] && DATE_ADDED="unknown"

    echo "${USERNAME},${FULLNAME},${EMAIL},${DATE_ADDED}" >> "$USERS_CSV"
    echo "✦ Backfilled existing account: $EMAIL"
done#!/bin/bash
# Fixed sync_users.sh

if [ "$EUID" -ne 0 ]; then
    echo "Please run as root (use sudo)."
    exit 1
fi

if [ $# -lt 1 ]; then
    echo "Usage: sudo $0 <domain>"
    echo "Example: sudo $0 nastp.lab"
    exit 1
fi

DOMAIN="$1"
SCRIPT_DIR="$(dirname "$0")"
USERS_CSV="$SCRIPT_DIR/users.csv"
CREDS_CSV="$SCRIPT_DIR/credentials.csv"

# Ensure CSV files exist with headers
[ -f "$USERS_CSV" ] || echo "username,full_name,email,date_added" > "$USERS_CSV"
[ -f "$CREDS_CSV" ] || echo "username,email,password" > "$CREDS_CSV"

echo "== Step 1: Backfilling existing system accounts into users.csv =="

# Read /etc/passwd and clean up trailing GECOS commas
grep "/home" /etc/passwd | while IFS=: read -r USERNAME PASS UID GID GECOS HOMEDIR SHELL; do
    # Strip Linux trailing commas (e.g., "Mohsin Rasul,,," -> "Mohsin Rasul")
    FULLNAME="$(echo "$GECOS" | cut -d',' -f1)"
    [ -z "$FULLNAME" ] && FULLNAME="$USERNAME"

    # Check if user already exists in users.csv (ignoring \r)
    if grep -q "^${USERNAME}," <(tr -d '\r' < "$USERS_CSV"); then
        continue
    fi

    EMAIL="${USERNAME}@${DOMAIN}"
    DATE_ADDED="$(stat -c '%y' "$HOMEDIR" 2>/dev/null | cut -d'.' -f1)"
    [ -z "$DATE_ADDED" ] && DATE_ADDED="unknown"

    echo "${USERNAME},${FULLNAME},${EMAIL},${DATE_ADDED}" >> "$USERS_CSV"
    echo "✦ Backfilled existing account: $EMAIL"
done

echo ""
echo "== Step 2: Syncing users.csv to Mail Server =="

TMP_FILE="$(mktemp)"
head -n 1 "$USERS_CSV" > "$TMP_FILE"

# Process users.csv while stripping hidden \r line endings
tail -n +2 "$USERS_CSV" | tr -d '\r' | while IFS=',' read -r USERNAME FULLNAME EMAIL DATE_ADDED; do
    [ -z "$USERNAME" ] && continue

    # Trim spaces
    USERNAME="$(echo "$USERNAME" | xargs)"
    FULLNAME="$(echo "$FULLNAME" | xargs)"
    EMAIL="$(echo "$EMAIL" | xargs)"
    DATE_ADDED="$(echo "$DATE_ADDED" | xargs)"

    [ -z "$EMAIL" ] && EMAIL="${USERNAME}@${DOMAIN}"
    [ -z "$FULLNAME" ] && FULLNAME="$USERNAME"

    # CASE 1: NEW USER (Does not exist on the Linux system yet)
    if ! id "$USERNAME" &>/dev/null; then
        PASSWORD="$(openssl rand -base64 12)"
        NOW="$(date '+%Y-%m-%d %H:%M:%S')"

        # Create system user without SSH/login shell access
        useradd -m -c "$FULLNAME" -s /usr/sbin/nologin "$USERNAME"
        echo "${USERNAME}:${PASSWORD}" | chpasswd

        # Build Maildir directories and enforce proper permissions
        mkdir -p "/home/$USERNAME/Maildir/cur" "/home/$USERNAME/Maildir/new" "/home/$USERNAME/Maildir/tmp"
        chown -R "$USERNAME:$USERNAME" "/home/$USERNAME/Maildir"
        chmod -R 700 "/home/$USERNAME/Maildir"

        # Log generated credentials
        echo "${USERNAME},${EMAIL},${PASSWORD}" >> "$CREDS_CSV"
        echo "✦ CREATED NEW ACCOUNT: $EMAIL"

        echo "${USERNAME},${FULLNAME},${EMAIL},${NOW}" >> "$TMP_FILE"

    # CASE 2: EXISTING USER (Verify Maildir structure)
    else
        mkdir -p "/home/$USERNAME/Maildir/cur" "/home/$USERNAME/Maildir/new" "/home/$USERNAME/Maildir/tmp"
        chown -R "$USERNAME:$USERNAME" "/home/$USERNAME/Maildir"
        chmod -R 700 "/home/$USERNAME/Maildir"

        [ -z "$DATE_ADDED" ] && DATE_ADDED="$(date '+%Y-%m-%d %H:%M:%S')"
        echo "${USERNAME},${FULLNAME},${EMAIL},${DATE_ADDED}" >> "$TMP_FILE"
        echo "✔ Verified existing account: $EMAIL"
    fi
done

mv "$TMP_FILE" "$USERS_CSV"
chmod 600 "$CREDS_CSV"

echo ""
echo "Sync complete!"

echo ""
echo "== Step 2: Syncing users.csv to Mail Server =="

TMP_FILE="$(mktemp)"
head -n 1 "$USERS_CSV" > "$TMP_FILE"

# Process users.csv while stripping hidden \r line endings
tail -n +2 "$USERS_CSV" | tr -d '\r' | while IFS=',' read -r USERNAME FULLNAME EMAIL DATE_ADDED; do
    [ -z "$USERNAME" ] && continue

    # Trim spaces
    USERNAME="$(echo "$USERNAME" | xargs)"
    FULLNAME="$(echo "$FULLNAME" | xargs)"
    EMAIL="$(echo "$EMAIL" | xargs)"
    DATE_ADDED="$(echo "$DATE_ADDED" | xargs)"

    [ -z "$EMAIL" ] && EMAIL="${USERNAME}@${DOMAIN}"
    [ -z "$FULLNAME" ] && FULLNAME="$USERNAME"

    # CASE 1: NEW USER (Does not exist on the Linux system yet)
    if ! id "$USERNAME" &>/dev/null; then
        PASSWORD="$(openssl rand -base64 12)"
        NOW="$(date '+%Y-%m-%d %H:%M:%S')"

        # Create system user without SSH/login shell access
        useradd -m -c "$FULLNAME" -s /usr/sbin/nologin "$USERNAME"
        echo "${USERNAME}:${PASSWORD}" | chpasswd

        # Build Maildir directories and enforce proper permissions
        mkdir -p "/home/$USERNAME/Maildir/cur" "/home/$USERNAME/Maildir/new" "/home/$USERNAME/Maildir/tmp"
        chown -R "$USERNAME:$USERNAME" "/home/$USERNAME/Maildir"
        chmod -R 700 "/home/$USERNAME/Maildir"

        # Log generated credentials
        echo "${USERNAME},${EMAIL},${PASSWORD}" >> "$CREDS_CSV"
        echo "✦ CREATED NEW ACCOUNT: $EMAIL"

        echo "${USERNAME},${FULLNAME},${EMAIL},${NOW}" >> "$TMP_FILE"

    # CASE 2: EXISTING USER (Verify Maildir structure)
    else
        mkdir -p "/home/$USERNAME/Maildir/cur" "/home/$USERNAME/Maildir/new" "/home/$USERNAME/Maildir/tmp"
        chown -R "$USERNAME:$USERNAME" "/home/$USERNAME/Maildir"
        chmod -R 700 "/home/$USERNAME/Maildir"

        [ -z "$DATE_ADDED" ] && DATE_ADDED="$(date '+%Y-%m-%d %H:%M:%S')"
        echo "${USERNAME},${FULLNAME},${EMAIL},${DATE_ADDED}" >> "$TMP_FILE"
        echo "✔ Verified existing account: $EMAIL"
    fi
done

mv "$TMP_FILE" "$USERS_CSV"
chmod 600 "$CREDS_CSV"

echo ""
echo "Sync complete!"
