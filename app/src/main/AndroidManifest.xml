package com.example.ios26launcher

import android.app.Activity
import android.content.ComponentName
import android.content.Intent
import android.content.pm.ResolveInfo
import android.graphics.Color
import android.graphics.Outline
import android.graphics.drawable.GradientDrawable
import android.hardware.camera2.CameraCharacteristics
import android.hardware.camera2.CameraManager
import android.media.AudioManager
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import android.text.TextUtils
import android.view.Gravity
import android.view.MotionEvent
import android.view.View
import android.view.ViewGroup
import android.view.ViewOutlineProvider
import android.widget.FrameLayout
import android.widget.ImageView
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.SeekBar
import android.widget.TextView
import android.widget.Toast

private val MATCH = ViewGroup.LayoutParams.MATCH_PARENT
private val WRAP = ViewGroup.LayoutParams.WRAP_CONTENT

class MainActivity : Activity() {

    private lateinit var root: FrameLayout
    private lateinit var homeContent: LinearLayout
    private lateinit var dock: LinearLayout
    private lateinit var scrim: View
    private lateinit var controlCenter: LinearLayout

    private var topInset = 0
    private var bottomInset = 0
    private var torchOn = false
    private var swipeFromCorner = false
    private var swipeStartY = 0f

    // Aplikasi yang masuk dock. Jika tidak ditemukan, dipakai 4 app pertama.
    private val dockPackages = listOf(
        "com.android.dialer", "com.google.android.dialer",
        "com.android.mms", "com.google.android.apps.messaging",
        "com.android.chrome", "com.android.camera", "com.google.android.GoogleCamera"
    )

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        window.statusBarColor = Color.TRANSPARENT
        window.navigationBarColor = Color.TRANSPARENT
        window.decorView.systemUiVisibility =
            View.SYSTEM_UI_FLAG_LAYOUT_STABLE or View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN

        root = FrameLayout(this).apply {
            background = GradientDrawable(
                GradientDrawable.Orientation.TOP_BOTTOM,
                intArrayOf(0xFF1B2A6B.toInt(), 0xFF5B3FA0.toInt(), 0xFFB0508F.toInt())
            )
            setOnApplyWindowInsetsListener { _, insets ->
                topInset = insets.systemWindowInsetTop
                bottomInset = insets.systemWindowInsetBottom
                applyInsets()
                insets
            }
        }

        homeContent = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL }
        root.addView(
            ScrollView(this).apply {
                isVerticalScrollBarEnabled = false
                addView(homeContent)
            },
            FrameLayout.LayoutParams(MATCH, MATCH)
        )

        dock = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            gravity = Gravity.CENTER_VERTICAL
            setPadding(dp(10), dp(10), dp(10), dp(10))
            background = glass(dp(30))
        }
        root.addView(dock, FrameLayout.LayoutParams(MATCH, WRAP).apply {
            gravity = Gravity.BOTTOM
            leftMargin = dp(16)
            rightMargin = dp(16)
            bottomMargin = dp(16)
        })

        scrim = View(this).apply {
            setBackgroundColor(Color.argb(90, 0, 0, 0))
            visibility = View.GONE
            setOnClickListener { hideControlCenter() }
        }
        root.addView(scrim, FrameLayout.LayoutParams(MATCH, MATCH))

        controlCenter = buildControlCenter()
        controlCenter.visibility = View.GONE
        root.addView(controlCenter, FrameLayout.LayoutParams(MATCH, WRAP).apply {
            gravity = Gravity.TOP
            leftMargin = dp(12)
            rightMargin = dp(12)
        })

        setContentView(root)
    }

    override fun onResume() {
        super.onResume()
        refreshApps()
    }

    override fun onBackPressed() {
        if (controlCenter.visibility == View.VISIBLE) hideControlCenter()
    }

    // Membaca sentuhan di level Activity, jadi swipe tetap terdeteksi walau ScrollView menangkapnya.
    override fun dispatchTouchEvent(ev: MotionEvent): Boolean {
        when (ev.actionMasked) {
            MotionEvent.ACTION_DOWN -> {
                swipeStartY = ev.y
                swipeFromCorner = ev.x > root.width * 0.55f && ev.y < dp(100) &&
                        controlCenter.visibility != View.VISIBLE
            }
            MotionEvent.ACTION_MOVE -> {
                if (swipeFromCorner && ev.y - swipeStartY > dp(70)) {
                    swipeFromCorner = false
                    showControlCenter()
                }
            }
            MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> swipeFromCorner = false
        }
        return super.dispatchTouchEvent(ev)
    }

    private fun applyInsets() {
        if (!::controlCenter.isInitialized) return
        homeContent.setPadding(dp(18), topInset + dp(24), dp(18), dp(150) + bottomInset)
        (dock.layoutParams as FrameLayout.LayoutParams).bottomMargin = bottomInset + dp(16)
        (controlCenter.layoutParams as FrameLayout.LayoutParams).topMargin = topInset + dp(8)
        dock.requestLayout()
        controlCenter.requestLayout()
    }

    private fun refreshApps() {
        val apps = loadApps()
        val dockApps = apps.filter { dockPackages.contains(it.activityInfo.packageName) }
            .ifEmpty { apps.take(4) }
            .take(4)
        val dockNames = dockApps.map { it.activityInfo.packageName }
        val gridApps = apps.filter { it.activityInfo.packageName !in dockNames }

        dock.removeAllViews()
        dockApps.forEach {
            dock.addView(appIcon(it, dp(60), false), LinearLayout.LayoutParams(0, WRAP, 1f))
        }

        homeContent.removeAllViews()
        gridApps.chunked(4).forEach { row ->
            val line = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
            row.forEach {
                line.addView(
                    appIcon(it, dp(60), true),
                    LinearLayout.LayoutParams(0, WRAP, 1f).apply { bottomMargin = dp(18) }
                )
            }
            repeat(4 - row.size) {
                line.addView(View(this), LinearLayout.LayoutParams(0, 0, 1f))
            }
            homeContent.addView(line)
        }
    }

    private fun loadApps(): List<ResolveInfo> {
        val intent = Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER)
        return packageManager.queryIntentActivities(intent, 0)
            .filter { it.activityInfo.packageName != packageName }
            .distinctBy { it.activityInfo.packageName }
            .sortedBy { it.loadLabel(packageManager).toString().lowercase() }
    }

    private fun appIcon(info: ResolveInfo, size: Int, withLabel: Boolean): View {
        val column = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER_HORIZONTAL
            setOnClickListener { openApp(info) }
        }
        column.addView(
            ImageView(this).apply {
                setImageDrawable(info.loadIcon(packageManager))
                clipToOutline = true
                outlineProvider = object : ViewOutlineProvider() {
                    override fun getOutline(view: View, outline: Outline) {
                        outline.setRoundRect(0, 0, view.width, view.height, size * 0.22f)
                    }
                }
            },
            LinearLayout.LayoutParams(size, size)
        )
        if (withLabel) {
            column.addView(
                TextView(this).apply {
                    text = info.loadLabel(packageManager)
                    setTextColor(Color.WHITE)
                    textSize = 11f
                    gravity = Gravity.CENTER
                    maxLines = 1
                    ellipsize = TextUtils.TruncateAt.END
                    setShadowLayer(dp(4).toFloat(), 0f, 0f, Color.argb(110, 0, 0, 0))
                },
                LinearLayout.LayoutParams(WRAP, WRAP).apply { topMargin = dp(6) }
            )
        }
        return column
    }

    private fun openApp(info: ResolveInfo) {
        val intent = Intent(Intent.ACTION_MAIN)
            .addCategory(Intent.CATEGORY_LAUNCHER)
            .setComponent(ComponentName(info.activityInfo.packageName, info.activityInfo.name))
            .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        safeStart(intent)
    }

    // ---------- Control Center ----------

    private fun buildControlCenter(): LinearLayout {
        val panel = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(dp(16), dp(16), dp(16), dp(16))
            background = glass(dp(32))
            isClickable = true // supaya sentuhan di panel tidak menutup panel
        }

        panel.addView(tileRow(
            tile("Senter") { toggleTorch() },
            tile("Wi-Fi") {
                safeStart(Intent(
                    if (Build.VERSION.SDK_INT >= 29) Settings.Panel.ACTION_WIFI
                    else Settings.ACTION_WIFI_SETTINGS
                ))
            }
        ))
        panel.addView(tileRow(
            tile("Bluetooth") { safeStart(Intent(Settings.ACTION_BLUETOOTH_SETTINGS)) },
            tile("Mode Pesawat") { safeStart(Intent(Settings.ACTION_AIRPLANE_MODE_SETTINGS)) }
        ))

        // Kecerahan: hanya berlaku untuk launcher ini (Android membatasi kecerahan sistem).
        val current = window.attributes.screenBrightness
        val startPct = if (current < 0f) 50 else (current * 100).toInt()
        panel.addView(caption("Kecerahan"))
        panel.addView(
            slider(100, startPct) { p ->
                val attrs = window.attributes
                attrs.screenBrightness = maxOf(p, 1) / 100f
                window.attributes = attrs
            },
            LinearLayout.LayoutParams(MATCH, WRAP)
        )

        // Volume musik.
        val am = getSystemService(AUDIO_SERVICE) as AudioManager
        val stream = AudioManager.STREAM_MUSIC
        panel.addView(caption("Volume"))
        panel.addView(
            slider(am.getStreamMaxVolume(stream), am.getStreamVolume(stream)) { v ->
                am.setStreamVolume(stream, v, 0)
            },
            LinearLayout.LayoutParams(MATCH, WRAP)
        )
        return panel
    }

    private fun showControlCenter() {
        if (controlCenter.visibility == View.VISIBLE) return
        scrim.alpha = 0f
        scrim.visibility = View.VISIBLE
        scrim.animate().alpha(1f).setDuration(200).start()
        controlCenter.alpha = 0f
        controlCenter.translationY = -dp(60).toFloat()
        controlCenter.visibility = View.VISIBLE
        controlCenter.animate().alpha(1f).translationY(0f).setDuration(250).start()
    }

    private fun hideControlCenter() {
        if (controlCenter.visibility != View.VISIBLE) return
        scrim.animate().alpha(0f).setDuration(200).withEndAction {
            scrim.visibility = View.GONE
        }.start()
        controlCenter.animate().alpha(0f).translationY(-dp(60).toFloat()).setDuration(200)
            .withEndAction { controlCenter.visibility = View.GONE }
            .start()
    }

    private fun toggleTorch() {
        try {
            val cm = getSystemService(CAMERA_SERVICE) as CameraManager
            val id = cm.cameraIdList.firstOrNull {
                cm.getCameraCharacteristics(it).get(CameraCharacteristics.FLASH_INFO_AVAILABLE) == true
            }
            if (id == null) {
                toast("Senter tidak tersedia")
                return
            }
            torchOn = !torchOn
            cm.setTorchMode(id, torchOn)
        } catch (e: Exception) {
            toast("Senter tidak bisa dipakai")
        }
    }

    // ---------- Helper UI ----------

    private fun tile(label: String, onClick: () -> Unit): TextView = TextView(this).apply {
        text = label
        setTextColor(Color.WHITE)
        textSize = 14f
        gravity = Gravity.CENTER_VERTICAL or Gravity.START
        setPadding(dp(16), dp(14), dp(16), dp(14))
        background = glass(dp(20))
        setOnClickListener { onClick() }
    }

    private fun tileRow(a: View, b: View): LinearLayout = LinearLayout(this).apply {
        orientation = LinearLayout.HORIZONTAL
        addView(a, LinearLayout.LayoutParams(0, WRAP, 1f).apply { setMargins(0, 0, dp(6), dp(12)) })
        addView(b, LinearLayout.LayoutParams(0, WRAP, 1f).apply { setMargins(dp(6), 0, 0, dp(12)) })
    }

    private fun caption(text: String): TextView = TextView(this).apply {
        this.text = text
        setTextColor(Color.argb(200, 255, 255, 255))
        textSize = 12f
        setPadding(dp(4), dp(12), 0, dp(4))
    }

    private fun slider(maxValue: Int, value: Int, onChange: (Int) -> Unit): SeekBar =
        SeekBar(this).apply {
            max = maxValue
            progress = value
            setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
                override fun onProgressChanged(bar: SeekBar?, p: Int, fromUser: Boolean) {
                    if (fromUser) onChange(p)
                }
                override fun onStartTrackingTouch(bar: SeekBar?) {}
                override fun onStopTrackingTouch(bar: SeekBar?) {}
            })
        }

    private fun glass(radius: Int) = GradientDrawable().apply {
        shape = GradientDrawable.RECTANGLE
        cornerRadius = radius.toFloat()
        setColor(Color.argb(55, 255, 255, 255))
        setStroke(dp(1), Color.argb(90, 255, 255, 255))
    }

    private fun safeStart(intent: Intent) {
        try {
            startActivity(intent)
        } catch (e: Exception) {
            toast("Tidak bisa dibuka di perangkat ini")
        }
    }

    private fun toast(msg: String) = Toast.makeText(this, msg, Toast.LENGTH_SHORT).show()

    private fun dp(v: Int): Int = (v * resources.displayMetrics.density).toInt()
}
