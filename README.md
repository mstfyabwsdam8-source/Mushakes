from pathlib import Path
import zipfile, textwrap

root = Path("/mnt/data/MushakesAndroid")
files = {
"settings.gradle.kts": """pluginManagement {
    repositories { google(); mavenCentral(); gradlePluginPortal() }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "Mushakes"
include(":app")
""",
"build.gradle.kts": """plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.21" apply false
}
""",
"gradle.properties": """org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
""",
"app/build.gradle.kts": """plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}
android {
    namespace = "com.mushakes.app"
    compileSdk = 35
    defaultConfig {
        applicationId = "com.mushakes.app"
        minSdk = 24
        targetSdk = 35
        versionCode = 1
        versionName = "0.1.0"
    }
    buildFeatures { compose = true }
}
dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.12.01"))
    implementation("androidx.activity:activity-compose:1.10.0")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.7")
    debugImplementation("androidx.compose.ui:ui-tooling")
}
""",
"app/src/main/AndroidManifest.xml": """<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:allowBackup="false"
        android:label="مشاكس"
        android:theme="@android:style/Theme.Material.Light.NoActionBar"
        android:supportsRtl="true">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
""",
"app/src/main/java/com/mushakes/app/MainActivity.kt": r'''package com.mushakes.app

import android.os.Bundle
import android.util.Base64
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Visibility
import androidx.compose.material.icons.filled.VisibilityOff
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.text.input.VisualTransformation
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import java.security.SecureRandom
import javax.crypto.SecretKeyFactory
import javax.crypto.spec.PBEKeySpec

private val Navy = Color(0xFF07152F)
private val Blue = Color(0xFF1769D2)
private val Pale = Color(0xFFEAF2FF)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MushakesApp(getSharedPreferences("mushakes_local", MODE_PRIVATE)) }
    }
}

@Composable
private fun MushakesApp(prefs: android.content.SharedPreferences) {
    var username by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    var confirm by remember { mutableStateOf("") }
    var reveal by remember { mutableStateOf(false) }
    var message by remember { mutableStateOf("") }
    var accountId by remember { mutableStateOf(prefs.getString("account_id", null)) }
    var savedName by remember { mutableStateOf(prefs.getString("username", null)) }
    var loggedIn by remember { mutableStateOf(false) }

    MaterialTheme(colorScheme = lightColorScheme(primary = Blue, background = Pale, surface = Color.White)) {
        Surface(Modifier.fillMaxSize(), color = Pale) {
            if (loggedIn && savedName != null && accountId != null) {
                Column(Modifier.fillMaxSize().background(Navy).padding(24.dp),
                    horizontalAlignment = Alignment.CenterHorizontally,
                    verticalArrangement = Arrangement.Center) {
                    Text("مـشاكس", color = Color.White, fontSize = 34.sp, fontWeight = FontWeight.Bold)
                    Text("تواصل .. بلا حدود 💙", color = Color(0xFF75B9FF))
                    Spacer(Modifier.height(32.dp))
                    Card(colors = CardDefaults.cardColors(containerColor = Color(0xFF10284D))) {
                        Column(Modifier.padding(24.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                            Text("أهلاً، $savedName", color = Color.White, fontSize = 22.sp)
                            Spacer(Modifier.height(10.dp))
                            Text("رقم حسابك", color = Color(0xFFB8D7FF))
                            Text(accountId!!, color = Color.White, fontSize = 28.sp, fontWeight = FontWeight.Bold)
                            Spacer(Modifier.height(14.dp))
                            Text("هذه النسخة تحفظ الحساب على هذا الجهاز فقط.", color = Color(0xFFB8D7FF))
                        }
                    }
                    Spacer(Modifier.height(24.dp))
                    Button(onClick = {
                        loggedIn = false; savedName = null; accountId = null; prefs.edit().clear().apply()
                    }) { Text("تسجيل الخروج ومسح الحساب المحلي") }
                }
            } else {
                Column(Modifier.fillMaxSize().verticalScroll(rememberScrollState()).padding(22.dp),
                    horizontalAlignment = Alignment.CenterHorizontally,
                    verticalArrangement = Arrangement.Center) {
                    Spacer(Modifier.height(24.dp))
                    Box(Modifier.size(82.dp).background(Blue, RoundedCornerShape(24.dp)),
                        contentAlignment = Alignment.Center) {
                        Text("م", color = Color.White, fontSize = 48.sp, fontWeight = FontWeight.Black)
                    }
                    Spacer(Modifier.height(14.dp))
                    Text("مـشاكس", color = Navy, fontSize = 32.sp, fontWeight = FontWeight.Bold)
                    Text("تواصل .. بلا حدود 💙", color = Blue)
                    Spacer(Modifier.height(28.dp))
                    Card(Modifier.fillMaxWidth(), shape = RoundedCornerShape(24.dp),
                        elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)) {
                        Column(Modifier.padding(20.dp)) {
                            Text("إنشاء حساب جديد", fontSize = 21.sp, fontWeight = FontWeight.Bold, color = Navy)
                            Spacer(Modifier.height(16.dp))
                            OutlinedTextField(username, { username = it }, Modifier.fillMaxWidth(),
                                label = { Text("اسم المستخدم") }, singleLine = true)
                            Spacer(Modifier.height(10.dp))
                            OutlinedTextField(password, { password = it }, Modifier.fillMaxWidth(),
                                label = { Text("كلمة المرور") }, singleLine = true,
                                visualTransformation = if (reveal) VisualTransformation.None else PasswordVisualTransformation(),
                                trailingIcon = {
                                    IconButton(onClick = { reveal = !reveal }) {
                                        Icon(if (reveal) Icons.Default.VisibilityOff else Icons.Default.Visibility,
                                            contentDescription = "إظهار كلمة المرور")
                                    }
                                })
                            Spacer(Modifier.height(10.dp))
                            OutlinedTextField(confirm, { confirm = it }, Modifier.fillMaxWidth(),
                                label = { Text("تأكيد كلمة المرور") }, singleLine = true,
                                visualTransformation = PasswordVisualTransformation())
                            Spacer(Modifier.height(14.dp))
                            Button(onClick = {
                                message = when {
                                    username.trim().length < 3 -> "اسم المستخدم يجب أن يكون 3 أحرف على الأقل."
                                    password.length < 8 -> "اختَر كلمة مرور من 8 أحرف على الأقل."
                                    password != confirm -> "كلمتا المرور غير متطابقتين."
                                    else -> {
                                        val id = generateAccountId(prefs)
                                        val salt = ByteArray(16).also { SecureRandom().nextBytes(it) }
                                        val hash = hashPassword(password, salt)
                                        prefs.edit().putString("username", username.trim())
                                            .putString("account_id", id)
                                            .putString("salt", Base64.encodeToString(salt, Base64.NO_WRAP))
                                            .putString("password_hash", Base64.encodeToString(hash, Base64.NO_WRAP))
                                            .apply()
                                        savedName = username.trim(); accountId = id; loggedIn = true
                                        password = ""; confirm = ""
                                        "تم إنشاء الحساب."
                                    }
                                }
                            }, Modifier.fillMaxWidth().height(52.dp), shape = RoundedCornerShape(16.dp)) {
                                Text("إنشاء الحساب", fontSize = 17.sp)
                            }
                            if (message.isNotBlank()) {
                                Spacer(Modifier.height(10.dp))
                                Text(message, color = Blue)
                            }
                        }
                    }
                    Spacer(Modifier.height(18.dp))
                    Text("نسخة أولية محلية: الحساب ورقمه يُحفظان على هذا الجهاز فقط. لا توجد محادثات أو مزامنة إنترنت بعد.",
                        color = Color(0xFF53657E), fontSize = 12.sp)
                    Spacer(Modifier.height(24.dp))
                }
            }
        }
    }
}

private fun generateAccountId(prefs: android.content.SharedPreferences): String {
    val random = SecureRandom()
    var id: String
    do { id = (1..10).joinToString("") { random.nextInt(10).toString() } }
    while (prefs.getString("account_id", null) == id)
    return id
}

private fun hashPassword(password: String, salt: ByteArray): ByteArray {
    val spec = PBEKeySpec(password.toCharArray(), salt, 120_000, 256)
    return SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256").generateSecret(spec).encoded
}
''',
"README_AR.md": """# مشاكس — النسخة الأولية للأندرويد

## المتاح
- إنشاء حساب باسم مستخدم وكلمة مرور.
- رقم حساب عشوائي من 10 أرقام.
- حفظ الحساب محلياً على الجهاز.
- اشتقاق كلمة المرور باستخدام PBKDF2 مع salt بدلاً من حفظها كنص واضح.

## غير المتاح بعد
لا يوجد خادم أو تسجيل دخول متعدد الأجهزة أو رسائل أو حالات أو مكالمات. رقم الحساب محلي وتجريبي، ولا يضمن التفرد بين جميع المستخدمين.

## البناء
يتطلب Android Studio على كمبيوتر واتصالاً بالإنترنت لتنزيل أدوات Gradle ومكتبات Android.
"""
}
for name, content in files.items():
    p = root / name
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(textwrap.dedent(content).lstrip(), encoding="utf-8")

zip_path = Path("/mnt/data/MushakesAndroid_source.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root.parent))
print(f"جهزت ملف المشروع: {zip_path}")
