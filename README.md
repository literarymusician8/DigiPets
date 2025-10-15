# DigiPets
Digital Pets
<#
 Upload Digi-Pets project to GitHub
 Created by GPT-5 🔨🤖🔧
#>

Write-Host "🐾 Welcome to Digi-Pets GitHub Uploader!" -ForegroundColor Cyan

# --- Get info ---
$GitUser = Read-Host "Enter your GitHub username"
$Token = Read-Host "Enter your GitHub Personal Access Token"
$Repo = "Digi-Pets"

# --- Unzip project if not already ---
if (Test-Path ".\Digi-Pets.zip") {
    Expand-Archive -Path ".\Digi-Pets.zip" -DestinationPath ".\Digi-Pets" -Force
    Write-Host "📦 Unzipped Digi-Pets.zip" -ForegroundColor Yellow
}

# --- Change directory ---
cd ".\Digi-Pets"

# --- Initialize Git repo if needed ---
if (!(Test-Path ".git")) {
    git init
    git branch -M main
}

# --- Connect to GitHub remote ---
$RepoUrl = "https://github.com/$GitUser/$Repo.git"

# Check if remote exists
$remotes = git remote
if ($remotes -notcontains "origin") {
    git remote add origin $RepoUrl
}

# --- Authenticate GitHub CLI if installed ---
if (Get-Command gh -ErrorAction SilentlyContinue) {
    Write-Host "🔐 Authenticating GitHub CLI..."
    gh auth login --with-token < $Token
} else {
    Write-Host ⚠️ GitHub CLI not found — pushing manually with HTTPS auth."
}

# --- Stage, commit, push ---
git add .
git commit -m "🚀 Initial Digi-Pets full project upload"
git push -u https://$GitUser:$Token@github.com/$GitUser/$Repo.git main

Write-Host "✅ Digi-Pets successfully uploaded to https://github.com/$GitUser/$Repo" -ForegroundColor Green
