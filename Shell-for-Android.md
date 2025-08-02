<html><head></head><body><h1>🐚 Shell Scripts for Android Development with Gradle</h1>
<blockquote>
<p><strong>Supercharge your Android development workflow with powerful shell automation</strong></p>
</blockquote>
<p><a href="https://developer.android.com/"><img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&amp;logo=android&amp;logoColor=white" alt="Android"></a>
<a href="https://gradle.org/"><img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&amp;logo=gradle&amp;logoColor=white" alt="Gradle"></a>
<a href="https://www.gnu.org/software/bash/"><img src="https://img.shields.io/badge/Shell_Script-121011?style=for-the-badge&amp;logo=gnu-bash&amp;logoColor=white" alt="Shell"></a>
<a href="https://developer.android.com/jetpack/compose"><img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&amp;logo=jetpack-compose&amp;logoColor=white" alt="Jetpack Compose"></a></p>
<hr>
<h2>🎯 Quick Navigation</h2>
<ul>
<li><a href="#-project-assessment">📊 Project Assessment</a></li>
<li><a href="#-xml-analysis">🔍 XML Analysis</a></li>
<li><a href="#-ui-testing">🎨 UI Testing</a></li>
<li><a href="#-build-automation">⚡ Build Automation</a></li>
<li><a href="#%EF%B8%8F-development-tools">🛠️ Development Tools</a></li>
</ul>
<hr>
<h2>📊 Project Assessment</h2>
<h3>🔍 <strong>Android Project Analyzer</strong></h3>
<p>Instantly understand your project structure and identify potential issues.</p>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;📋 Click to expand script&lt;/b&gt;&lt;/summary&gt;
<pre><code class="language-bash">#!/bin/bash
# Android Project Assessment - Quick project health check

PROJECT_PATH="${1:-$(pwd)}"
echo "🔍 Analyzing Android project at: $PROJECT_PATH"

# Project type detection
if [ -f "pubspec.yaml" ]; then
    echo "✅ Flutter Project"
elif [ -f "package.json" ] &amp;&amp; grep -q "react-native" package.json; then
    echo "✅ React Native Project"  
elif [ -f "build.gradle" ]; then
    echo "✅ Native Android Project"
    # Check for Compose
    if grep -r "compose" . --include="*.gradle*" &gt;/dev/null; then
        echo "   └── 🎨 Jetpack Compose detected"
    fi
fi

# Quick stats
java_files=$(find . -name "*.java" -not -path "./build/*" | wc -l)
kotlin_files=$(find . -name "*.kt" -not -path "./build/*" | wc -l)
xml_files=$(find . -name "*.xml" -not -path "./build/*" | wc -l)

echo "📊 Project Stats:"
echo "   └── Java files: $java_files"
echo "   └── Kotlin files: $kotlin_files" 
echo "   └── XML files: $xml_files"
</code></pre>
&lt;/details&gt;
&lt;div align="center"&gt;
<pre><code class="language-bash"># 🚀 Quick Usage
wget -O assess.sh [raw-url] &amp;&amp; chmod +x assess.sh &amp;&amp; ./assess.sh
</code></pre>
&lt;/div&gt;
<p><strong>Features:</strong></p>
<ul>
<li>✅ Auto-detects project type (Flutter, React Native, Native Android)</li>
<li>📊 Provides comprehensive file statistics</li>
<li>🔍 Identifies missing configurations</li>
<li>⚠️ Flags potential issues</li>
</ul>
<hr>
<h2>🔍 XML Analysis</h2>
<h3>📄 <strong>XML Content Analyzer</strong></h3>
<p>Deep dive into your Android XML resources with intelligent parsing.</p>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;🎨 Click to expand script&lt;/b&gt;&lt;/summary&gt;
<pre><code class="language-bash">#!/bin/bash
# XML Content Analyzer - Understand your Android resources

analyze_manifest() {
    local manifest="$1"
    echo "📱 AndroidManifest.xml Analysis:"
    
    # Extract key info
    package=$(grep 'package=' "$manifest" | sed 's/.*package="\([^"]*\)".*/\1/')
    activities=$(grep -c '&lt;activity' "$manifest")
    permissions=$(grep -c 'uses-permission' "$manifest")
    
    echo "   └── Package: $package"
    echo "   └── Activities: $activities"
    echo "   └── Permissions: $permissions"
    
    # List permissions
    if [ $permissions -gt 0 ]; then
        echo "   └── Permission List:"
        grep 'uses-permission' "$manifest" | \
        sed 's/.*android:name="\([^"]*\)".*/       • \1/'
    fi
}

analyze_layouts() {
    echo "🎨 Layout Analysis:"
    find ./res/layout -name "*.xml" 2&gt;/dev/null | while read layout; do
        filename=$(basename "$layout")
        views=$(grep -o '&lt;[A-Za-z][A-Za-z0-9]*' "$layout" | sort | uniq -c | sort -nr)
        echo "   📄 $filename"
        echo "$views" | head -3 | sed 's/^/       └── /'
    done
}

# Main execution
find . -name "AndroidManifest.xml" | head -1 | while read manifest; do
    analyze_manifest "$manifest"
done

analyze_layouts
</code></pre>
&lt;/details&gt;
&lt;div align="center"&gt;

Resource Type | Purpose | Example
-- | -- | --
🏗️ Manifest | App configuration | AndroidManifest.xml
🎨 Layouts | UI structure | activity_main.xml
📚 Values | Text & styling | strings.xml, colors.xml
🖼️ Drawables | Graphics & icons | ic_launcher.xml


<hr>
<h2>🤝 Contributing</h2>
<p>Found a useful script? Want to improve existing ones?</p>
<ol>
<li>Fork the repository</li>
<li>Create your feature branch (<code>git checkout -b feature/amazing-script</code>)</li>
<li>Commit your changes (<code>git commit -m 'Add amazing script'</code>)</li>
<li>Push to the branch (<code>git push origin feature/amazing-script</code>)</li>
<li>Open a Pull Request</li>
</ol>
<hr>
<h2>📄 License</h2>
<pre><code>MIT License - Feel free to use these scripts in your projects!
</code></pre>
<hr>
&lt;div align="center"&gt;
<p><strong>⭐ Star this repo if these scripts helped you!</strong></p>
<p><a href="https://github.com/username/repo/stargazers"><img src="https://img.shields.io/github/stars/username/repo?style=social" alt="GitHub stars"></a></p>
&lt;/div&gt;
<blockquote>
<p><strong>💡 Remember:</strong> Automation is not about being lazy, it's about being efficient and reducing human error in repetitive tasks.</p>
</blockquote>
<hr>
&lt;div align="center"&gt;
&lt;sub&gt;Made with ❤️ for the Android development community&lt;/sub&gt;
&lt;/div&gt;</body></html># 🐚 Shell Scripts for Android Development with Gradle

> **Supercharge your Android development workflow with powerful shell automation**

[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org/)
[![Shell](https://img.shields.io/badge/Shell_Script-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpack-compose&logoColor=white)](https://developer.android.com/jetpack/compose)

---

## 🎯 Quick Navigation

- [[📊 Project Assessment](https://github.com/hamzariffic/MVVM/wiki/_new#-project-assessment)](#-project-assessment)
- [[🔍 XML Analysis](https://github.com/hamzariffic/MVVM/wiki/_new#-xml-analysis)](#-xml-analysis) 
- [[🎨 UI Testing](https://github.com/hamzariffic/MVVM/wiki/_new#-ui-testing)](#-ui-testing)
- [[⚡ Build Automation](https://github.com/hamzariffic/MVVM/wiki/_new#-build-automation)](#-build-automation)
- [[🛠️ Development Tools](https://github.com/hamzariffic/MVVM/wiki/_new#%EF%B8%8F-development-tools)](#️-development-tools)

---

## 📊 Project Assessment

### 🔍 **Android Project Analyzer**

Instantly understand your project structure and identify potential issues.

<details>
<summary><b>📋 Click to expand script</b></summary>

```bash
#!/bin/bash
# Android Project Assessment - Quick project health check

PROJECT_PATH="${1:-$(pwd)}"
echo "🔍 Analyzing Android project at: $PROJECT_PATH"

# Project type detection
if [ -f "pubspec.yaml" ]; then
    echo "✅ Flutter Project"
elif [ -f "package.json" ] && grep -q "react-native" package.json; then
    echo "✅ React Native Project"  
elif [ -f "build.gradle" ]; then
    echo "✅ Native Android Project"
    # Check for Compose
    if grep -r "compose" . --include="*.gradle*" >/dev/null; then
        echo "   └── 🎨 Jetpack Compose detected"
    fi
fi

# Quick stats
java_files=$(find . -name "*.java" -not -path "./build/*" | wc -l)
kotlin_files=$(find . -name "*.kt" -not -path "./build/*" | wc -l)
xml_files=$(find . -name "*.xml" -not -path "./build/*" | wc -l)

echo "📊 Project Stats:"
echo "   └── Java files: $java_files"
echo "   └── Kotlin files: $kotlin_files" 
echo "   └── XML files: $xml_files"
```

</details>

<div align="center">

```bash
# 🚀 Quick Usage
wget -O assess.sh [raw-url] && chmod +x assess.sh && ./assess.sh
```

</div>

**Features:**
- ✅ Auto-detects project type (Flutter, React Native, Native Android)
- 📊 Provides comprehensive file statistics  
- 🔍 Identifies missing configurations
- ⚠️ Flags potential issues

---

## 🔍 XML Analysis

### 📄 **XML Content Analyzer**

Deep dive into your Android XML resources with intelligent parsing.

<details>
<summary><b>🎨 Click to expand script</b></summary>

```bash
#!/bin/bash
# XML Content Analyzer - Understand your Android resources

analyze_manifest() {
    local manifest="$1"
    echo "📱 AndroidManifest.xml Analysis:"
    
    # Extract key info
    package=$(grep 'package=' "$manifest" | sed 's/.*package="\([^"]*\)".*/\1/')
    activities=$(grep -c '<activity' "$manifest")
    permissions=$(grep -c 'uses-permission' "$manifest")
    
    echo "   └── Package: $package"
    echo "   └── Activities: $activities"
    echo "   └── Permissions: $permissions"
    
    # List permissions
    if [ $permissions -gt 0 ]; then
        echo "   └── Permission List:"
        grep 'uses-permission' "$manifest" | \
        sed 's/.*android:name="\([^"]*\)".*/       • \1/'
    fi
}

analyze_layouts() {
    echo "🎨 Layout Analysis:"
    find ./res/layout -name "*.xml" 2>/dev/null | while read layout; do
        filename=$(basename "$layout")
        views=$(grep -o '<[A-Za-z][A-Za-z0-9]*' "$layout" | sort | uniq -c | sort -nr)
        echo "   📄 $filename"
        echo "$views" | head -3 | sed 's/^/       └── /'
    done
}

# Main execution
find . -name "AndroidManifest.xml" | head -1 | while read manifest; do
    analyze_manifest "$manifest"
done

analyze_layouts
```

</details>

<div align="center">

| Resource Type | Purpose | Example |
|---------------|---------|---------|
| 🏗️ **Manifest** | App configuration | `AndroidManifest.xml` |
| 🎨 **Layouts** | UI structure | `activity_main.xml` |
| 📚 **Values** | Text & styling | `strings.xml`, `colors.xml` |
| 🖼️ **Drawables** | Graphics & icons | `ic_launcher.xml` |

</div>

---

## 🎨 UI Testing

### 🧪 **Jetpack Compose Tester**

Comprehensive testing suite for Compose-based Android applications.

<details>
<summary><b>⚡ Click to expand advanced testing</b></summary>

```bash
#!/bin/bash
# Jetpack Compose UI Testing Suite

test_compose_structure() {
    echo "🎨 Analyzing Compose Structure..."
    
    # Find all Composable functions
    composables=$(find . -name "*.kt" -exec grep -l "@Composable" {} \;)
    total_composables=$(echo "$composables" | wc -l)
    
    echo "   └── Total Composable files: $total_composables"
    
    # Check for Preview annotations
    previews=$(find . -name "*.kt" -exec grep -c "@Preview" {} \; | awk '{sum+=$1} END {print sum+0}')
    echo "   └── Preview annotations: $previews"
    echo "   └── Preview coverage: $(($previews * 100 / ($total_composables + 1)))%"
    
    # Analyze each Composable file
    echo "$composables" | while read file; do
        if [ -n "$file" ]; then
            filename=$(basename "$file" .kt)
            funcs=$(grep -c "@Composable" "$file")
            echo "   📱 $filename: $funcs composables"
        fi
    done
}

test_navigation() {
    echo "🗺️ Navigation Testing..."
    
    nav_files=$(find . -name "*.kt" -exec grep -l "NavHost\|NavController" {} \;)
    if [ -n "$nav_files" ]; then
        echo "   ✅ Navigation Compose detected"
        routes=$(echo "$nav_files" | xargs grep -h 'composable(' | wc -l)
        echo "   └── Navigation routes: $routes"
    else
        echo "   ⚠️ No Navigation Compose found"
    fi
}

test_build_system() {
    echo "🔧 Build System Check..."
    
    if [ -x "./gradlew" ]; then
        echo "   ✅ Gradle wrapper available"
        
        # Quick dependency check
        echo "   └── Checking dependencies..."
        timeout 30s ./gradlew dependencies --quiet >/dev/null 2>&1
        [ $? -eq 0 ] && echo "   ✅ Dependencies OK" || echo "   ⚠️ Dependency issues"
        
        # Lint check
        echo "   └── Running lint analysis..."
        ./gradlew lintDebug --quiet >/dev/null 2>&1
        [ $? -eq 0 ] && echo "   ✅ Lint passed" || echo "   ⚠️ Lint issues found"
    fi
}

# Execute all tests
test_compose_structure
test_navigation
test_build_system

echo ""
echo "🚀 Test Commands:"
echo "   Build:     ./gradlew assembleDebug"
echo "   Test:      ./gradlew testDebugUnitTest" 
echo "   Install:   ./gradlew installDebug"
echo "   Lint:      ./gradlew lintDebug"
```

</details>

### 📱 **Device Testing Automation**

```bash
# Quick device deployment
deploy_and_test() {
    echo "📱 Deploying to connected devices..."
    
    # Build and install
    ./gradlew assembleDebug installDebug
    
    # Launch app
    package_name=$(grep 'applicationId' app/build.gradle | sed 's/.*"\(.*\)".*/\1/')
    adb shell am start -n "$package_name/.MainActivity"
    
    # Capture logs
    echo "📋 Capturing logs (Ctrl+C to stop)..."
    adb logcat | grep -E "(ERROR|FATAL|$package_name)"
}
```

---

## ⚡ Build Automation

### 🏗️ **Multi-Variant Builder**

<details>
<summary><b>🔥 Advanced build automation</b></summary>

```bash
#!/bin/bash
# Multi-Variant Build System

VARIANTS=("debug" "release")
ARCHITECTURES=("arm64-v8a" "armeabi-v7a")

build_all_variants() {
    echo "🏗️ Building all variants..."
    
    for variant in "${VARIANTS[@]}"; do
        echo "   🔨 Building $variant..."
        
        if [ "$variant" = "release" ]; then
            # Sign release builds
            ./gradlew assemble${variant^} \
                -Pandroid.injected.signing.store.file="$KEYSTORE_PATH" \
                -Pandroid.injected.signing.store.password="$KEYSTORE_PASSWORD"
        else
            ./gradlew assemble${variant^}
        fi
        
        if [ $? -eq 0 ]; then
            echo "   ✅ $variant build successful"
        else
            echo "   ❌ $variant build failed"
            exit 1
        fi
    done
}

generate_build_report() {
    echo "📊 Build Report Generation..."
    
    # APK sizes
    echo "   📦 APK Sizes:"
    find ./app/build/outputs/apk -name "*.apk" | while read apk; do
        size=$(du -h "$apk" | cut -f1)
        name=$(basename "$apk")
        echo "      └── $name: $size"
    done
    
    # Test results
    ./gradlew testDebugUnitTest
    echo "   🧪 Unit Tests: $(grep -c 'PASSED' app/build/test-results/testDebugUnitTest/TEST-*.xml 2>/dev/null || echo '0') passed"
}

# Performance profiling
profile_build() {
    echo "⚡ Build Performance Profiling..."
    
    time_start=$(date +%s)
    ./gradlew clean assembleDebug --profile
    time_end=$(date +%s)
    
    build_time=$((time_end - time_start))
    echo "   ⏱️ Total build time: ${build_time}s"
    
    # Find profile report
    profile_report=$(find . -name "profile-*.html" | head -1)
    [ -n "$profile_report" ] && echo "   📊 Profile report: $profile_report"
}

build_all_variants
generate_build_report
```

</details>

---

## 🛠️ Development Tools

### 🔧 **Development Environment Setup**

```bash
#!/bin/bash
# One-click development setup

setup_android_env() {
    echo "🔧 Setting up Android development environment..."
    
    # Check Android SDK
    if [ -z "$ANDROID_HOME" ]; then
        echo "⚠️ ANDROID_HOME not set"
        echo "💡 Add to ~/.bashrc: export ANDROID_HOME=/path/to/android-sdk"
    else
        echo "✅ Android SDK: $ANDROID_HOME"
    fi
    
    # Check Java
    java_version=$(java -version 2>&1 | head -1)
    echo "☕ Java: $java_version"
    
    # Check Gradle
    if [ -x "./gradlew" ]; then
        gradle_version=$(./gradlew --version | grep "Gradle" | head -1)
        echo "🐘 $gradle_version"
    fi
    
    # Setup Git hooks
    setup_git_hooks
}

setup_git_hooks() {
    echo "🎣 Setting up Git hooks..."
    
    # Pre-commit hook for code quality
    cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
echo "🔍 Running pre-commit checks..."

# Lint check
./gradlew lintDebug --quiet
if [ $? -ne 0 ]; then
    echo "❌ Lint check failed"
    exit 1
fi

# Unit tests
./gradlew testDebugUnitTest --quiet
if [ $? -ne 0 ]; then
    echo "❌ Unit tests failed"
    exit 1
fi

echo "✅ Pre-commit checks passed"
EOF

    chmod +x .git/hooks/pre-commit
    echo "   ✅ Pre-commit hook installed"
}

# ADB helper functions
adb_helpers() {
    echo "📱 ADB Helper Functions:"
    
    alias adb-restart="adb kill-server && adb start-server"
    alias adb-install="./gradlew installDebug"
    alias adb-logs="adb logcat | grep \$(grep applicationId app/build.gradle | sed 's/.*\"\(.*\)\".*/\1/')"
    alias adb-clear="adb shell pm clear \$(grep applicationId app/build.gradle | sed 's/.*\"\(.*\)\".*/\1/')"
    
    echo "   └── adb-restart: Restart ADB server"
    echo "   └── adb-install: Build and install debug APK"
    echo "   └── adb-logs: Filter logs for your app"
    echo "   └── adb-clear: Clear app data"
}
```

---

## 📚 Resources & Best Practices

### 🎯 **Script Organization**

```
scripts/
├── 📊 analysis/
│   ├── assess_project.sh
│   ├── analyze_xml.sh
│   └── detect_presentation.sh
├── 🧪 testing/
│   ├── test_compose_ui.sh
│   ├── run_tests.sh
│   └── device_testing.sh
├── 🏗️ build/
│   ├── build_variants.sh
│   ├── deploy.sh
│   └── profile.sh
└── 🛠️ utils/
    ├── setup_env.sh
    ├── git_hooks.sh
    └── adb_helpers.sh
```

### 💡 **Pro Tips**

| Tip | Command | Description |
|-----|---------|-------------|
| 🚀 **Fast Build** | `./gradlew assembleDebug --parallel` | Parallel compilation |
| 🧹 **Clean Build** | `./gradlew clean build` | Fresh build |
| 📊 **Build Scan** | `./gradlew build --scan` | Performance insights |
| 🔍 **Dependencies** | `./gradlew dependencies` | Dependency tree |
| 🧪 **Test Report** | `./gradlew test --continue` | All tests with report |

---

## 🤝 Contributing

Found a useful script? Want to improve existing ones? 

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-script`)
3. Commit your changes (`git commit -m 'Add amazing script'`)
4. Push to the branch (`git push origin feature/amazing-script`)
5. Open a Pull Request

---

## 📄 License

```
MIT License - Feel free to use these scripts in your projects!
```

---

<div align="center">

**⭐ Star this repo if these scripts helped you!**

[![GitHub stars](https://img.shields.io/github/stars/username/repo?style=social)](https://github.com/username/repo/stargazers)

</div>

> **💡 Remember:** Automation is not about being lazy, it's about being efficient and reducing human error in repetitive tasks.

---

<div align="center">
<sub>Made with ❤️ for the Android development community</sub>
</div>