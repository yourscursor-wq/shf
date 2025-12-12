# Git Repository Setup Guide

This guide will help you set up this project as a Git repository and publish it.

## Prerequisites

- Git installed on your system
- GitHub/GitLab/Bitbucket account (optional, for remote repository)

## Initial Setup

### 1. Initialize Git Repository

```bash
# Navigate to project directory
cd /path/to/smart-chrism-shop

# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Smart Chrism Shop e-commerce platform"
```

### 2. Verify Sensitive Files Are Excluded

Before committing, verify that `config.php` is NOT tracked:

```bash
# Check git status
git status

# Verify config.php is ignored
git check-ignore config.php
# Should output: config.php
```

### 3. Create Remote Repository (Optional)

#### GitHub

1. Create a new repository on GitHub
2. Add remote:
   ```bash
   git remote add origin https://github.com/yourusername/smart-chrism-shop.git
   ```
3. Push to GitHub:
   ```bash
   git branch -M main
   git push -u origin main
   ```

#### GitLab

1. Create a new project on GitLab
2. Add remote:
   ```bash
   git remote add origin https://gitlab.com/yourusername/smart-chrism-shop.git
   ```
3. Push to GitLab:
   ```bash
   git branch -M main
   git push -u origin main
   ```

## Important Files

### Files Included in Repository

- ✅ `config.example.php` - Template configuration file
- ✅ `README.md` - Project documentation
- ✅ `CHANGELOG.md` - Version history
- ✅ `LICENSE` - License file
- ✅ All PHP source files
- ✅ CSS and JavaScript files
- ✅ HTML templates

### Files Excluded from Repository

- ❌ `config.php` - Contains sensitive credentials (use `config.example.php` instead)
- ❌ `*.log` - Log files
- ❌ `uploads/*` - User uploaded files (except `.gitkeep` and `.htaccess`)
- ❌ `test_*.php` - Test files
- ❌ `debug_*.php` - Debug files
- ❌ `setup_*.php` - Setup files (optional, can be kept for initial setup)

## Post-Clone Setup

After cloning the repository, users need to:

1. **Copy configuration template:**
   ```bash
   cp config.example.php config.php
   ```

2. **Edit `config.php` with their credentials:**
   - Database credentials
   - M-Pesa API credentials
   - Other configuration

3. **Run setup scripts:**
   - Visit `setup_database.php` to create database tables
   - Visit `setup_admin.php` to create admin account

4. **Set proper permissions:**
   ```bash
   chmod 755 uploads/
   chmod 644 config.php
   ```

## Branch Strategy

Recommended branch structure:

- `main` - Production-ready code
- `develop` - Development branch
- `feature/*` - Feature branches
- `hotfix/*` - Hotfix branches

## Commit Message Guidelines

Use clear, descriptive commit messages:

```
feat: Add Equity STK Push payment integration
fix: Resolve admin login password toggle issue
docs: Update README with payment setup instructions
refactor: Improve error handling in payment API
```

## Security Checklist

Before pushing to public repository:

- [ ] Verify `config.php` is in `.gitignore`
- [ ] Check for hardcoded credentials in code
- [ ] Remove test/debug files or ensure they're ignored
- [ ] Review all files for sensitive information
- [ ] Update `README.md` with setup instructions
- [ ] Ensure `config.example.php` has placeholder values only

## Deployment

After cloning and setting up:

1. Copy `config.example.php` to `config.php`
2. Configure database and API credentials
3. Run `setup_database.php` via browser
4. Create admin account via `setup_admin.php`
5. Test the application
6. Remove setup files if desired (they're in `.gitignore`)

## Troubleshooting

### Issue: config.php is being tracked

**Solution:**
```bash
# Remove from git tracking (but keep local file)
git rm --cached config.php
git commit -m "Remove config.php from tracking"
```

### Issue: Large files in uploads/

**Solution:**
```bash
# Remove uploaded files from git history if accidentally committed
git rm -r --cached uploads/*
git commit -m "Remove uploaded files from tracking"
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Commit with clear messages
5. Push to your fork
6. Create a pull request

---

**Note:** Always review `.gitignore` before committing to ensure sensitive files are excluded.

