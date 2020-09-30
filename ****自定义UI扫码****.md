若需要完全的自定义UI,流程如下


**创建小部件View**
 - 扫码条View(播放扫码条动画)   //默认 ScanBarView
 - 扫码区域View(确定解析区域)  
 - 手电筒View(可提示打开关闭手电筒)  //默认 ScanLightView 
 - 定位点View(扫码成功后的位置提示)  //默认 LocationView
  
**编写XML布局，将小部件View配好位置信息**

**创建容器View**
扫码的本身，继承FreeZxingView，传入上步XML

----

### 扫码条View
以默认的为例，需实现**ScanBarCallBack**
```
class ScanBarView @JvmOverloads constructor(context: Context, attributeSet: AttributeSet? = null, def: Int = 0) :
        FrameLayout(context, attributeSet, def), ScanBarCallBack {

    private val ALPHA_LENGHT = 100f

    private val barView: ImageView by lazy {
        val view = ImageView(context)
        view.layoutParams = ViewGroup.LayoutParams(-1, Utils.dp2px(50f))
        view.setBackgroundResource(R.drawable.ic_scan_bar)
        view
    }

    init {
        post {
            addView(barView)
            startAnim()
        }
    }

    private var animator: ValueAnimator? = null

    fun startAnim() {
        if (animator != null && animator?.isRunning!!) {
            return
        }

        if (measuredHeight == 0)
            return

        visibility = View.VISIBLE
        animator = ValueAnimator.ofFloat(0f, measuredHeight.toFloat())
                .setDuration(2000)
        animator?.addUpdateListener { it ->
            val values = it.animatedValue as Float
            alpha = if (values <= ALPHA_LENGHT) {
                values / ALPHA_LENGHT
            } else {
                (measuredHeight - values) / ALPHA_LENGHT
            }
            translationY = values
        }
        animator?.repeatCount = Int.MAX_VALUE - 1
        animator?.repeatMode = ValueAnimator.RESTART
        animator?.start()
    }

    fun stopAnim() {
        visibility = View.INVISIBLE
        animator?.cancel()
    }

    override fun startScanAnimator() {
        startAnim()
    }

    override fun cameraStartLaterInit() {

    }

    override fun stopScanAnimator() {
        stopAnim()
    }
}
```
主要实现以下两个方法，用于播放停止动画

```
  void startScanAnimator();

  void stopScanAnimator();
```
该方法会在相机启动后做View初始化工作，例如从后台切回前台
```
  void cameraStartLaterInit();
```

### 扫码区域View
该View不限制类型， 你可以根据需求添加背景图片之类。该View将会对应可视区域里的扫码区域

### 手电筒View(可提示打开关闭手电筒)
以默认为例，需实现**ScanLightViewCallBack**

```
public class ScanLightView extends FrameLayout implements ScanLightViewCallBack {

    private TextView tv;
    private ImageView iv;

    private boolean isOpen;

    Runnable open;
    Runnable close;

    public ScanLightView(Context context) {
        super(context);
        initView();
    }

    public ScanLightView(Context context, AttributeSet attrs) {
        super(context, attrs);
        initView();
    }

    public ScanLightView(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        initView();
    }

    private void initView() {
        View v = LayoutInflater.from(getContext()).inflate(R.layout.light_layout, null);
        iv = v.findViewById(R.id.light_img);
        tv = v.findViewById(R.id.light_text);
        addView(v);
        setOnClickListener(v1 -> toggle());
    }

    public void toggle() {
        if (tv.getText().equals("轻触照亮"))
            open();
        else close();
    }

    private void open() {
        if (open != null)
            open.run();
        isOpen = true;
        tv.setText("轻触关闭");
        iv.setImageDrawable(getContext().getResources().getDrawable(R.drawable.light_open));
    }

    private void close() {
        if (close != null)
            close.run();
        isOpen = false;
        tv.setText("轻触照亮");
        iv.setImageDrawable(getContext().getResources().getDrawable(R.drawable.light_close));

    }


    @Override
    public void lightBrighter() {
        setVisibility(View.VISIBLE);
    }

    @Override
    public void lightDark() {
        if (!isOpen)
            setVisibility(View.GONE);
    }

    @Override
    public void regLightOperator(Runnable open, Runnable close) {
        this.open = open;
        this.close = close;
    }

    @Override
    public void cameraStartLaterInit() {
        close();
        setVisibility(View.GONE);
    }

}

```
ScanLightViewCallBack 提供以下接口
```
	//光线变亮
    void lightBrighter();

    //光线变暗
    void lightDark();

    //闪光灯打开关闭
    void regLightOperator(Runnable open, Runnable close);
```
你需要在regLightOperator中保存打开关闭手电筒的Runnable,  并在合适的时机调用。  例如在lightBrighter方法中显示手电筒， 点击手电筒调用open，在lightDark方法中判断，如果手电筒已经打开则不操作， 不然则隐藏View。 

### 定位点View(扫码成功后的位置提示)
以默认的为例，需实现**ScanLocViewCallBack**

```
class LocationView @JvmOverloads constructor(context: Context, attributeSet: AttributeSet? = null, def: Int = 0) :
        androidx.appcompat.widget.AppCompatImageView(context, attributeSet, def), ScanLocViewCallBack {

    override fun cameraStartLaterInit() {
        visibility = View.GONE
        setImageResource(R.drawable.ic_qr_loc)
    }

    override fun toLocation(qrPoint: PointF, run: Runnable) {
        visibility = View.VISIBLE
        translationX = (qrPoint.x - layoutParams.width / 2)
        translationY = (qrPoint.y - layoutParams.height / 2)
        scaleX = 0f
        scaleY = 0f
        animate().scaleX(1f)
                .scaleY(1f)
                .setDuration(300)
                .setListener(object : AnimatorListenerAdapter() {
                    override fun onAnimationEnd(animation: Animator?) {
                        run.run()
                    }
                })
                .start()
    }
}
```
只需实现ScanLocViewCallBack接口提供的toLocation方法
qrPoint 为二维码中心坐标，run是之后的回调事件，  如果你不想展示定位点， 那么设置为隐藏后回调里边可以直接调用run()
 
### 配置布局
以默认为例

```
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/base_floor"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <com.ailiwean.core.view.LocationView
        android:id="@+id/locView"
        android:layout_width="45dp"
        android:layout_height="45dp"
        android:alpha="0.7"
        android:visibility="gone" />

    <com.ailiwean.core.view.ScanBarView
        android:id="@+id/scanBarView"
        android:layout_width="match_parent"
        android:layout_height="400dp"
        android:layout_marginTop="70dp" />

    <com.ailiwean.core.view.ScanLightView
        android:id="@+id/lightView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom|center_horizontal"
        android:layout_marginBottom="20dp" />

    <View
        android:id="@+id/scanRectView"
        android:layout_width="200dp"
        android:layout_height="200dp"
        android:layout_gravity="center" />


    <com.ailiwean.core.view.MaskView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:camera_clearById="@id/scanRectView"
        app:camera_maskBgColor="#5f000000" />

</FrameLayout>
```
提供了默认遮罩层MaskView， 解析区域可以多层嵌套，参考点是屏幕所以并不影响

### 创建容器View

```
open class NBZxingView @JvmOverloads constructor(context: Context, attributeSet: AttributeSet? = null, def: Int = 0) :
        FreeZxingView(context, attributeSet, def) {

    override fun resultBack(content: String) {
        Toast.makeText(context, content, Toast.LENGTH_SHORT).show()
    }

    override fun provideFloorView(): Int {
        return R.layout.nbzxing_default_floorview
    }

    override fun provideParseRectView(): View? {
        return scanRectView
    }

    override fun provideLightView(): ScanLightViewCallBack? {
        return lightView
    }

    override fun provideLocView(): ScanLocViewCallBack? {
        return locView
    }

    override fun provideScanBarView(): ScanBarCallBack? {
        return scanBarView
    }

}
```
provideFloorView()方法中传入我们配好的布局即可。剩下的流程与默认的UI用法完全相同


[默认UI扫码](https://github.com/ailiwean/NBZxing/wiki/****%E9%BB%98%E8%AE%A4UI%E6%89%AB%E7%A0%81****)