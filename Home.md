## 1.import and use SDK
### 1.1	导入module工程fitpolosupport
### 1.2	配置settings.gradle文件，引用fitpolosupport工程：

	include ':app',':fitpolosupport'

### 1.3	编辑主工程的build.gradle文件：

	dependencies {
	    compile fileTree(dir: 'libs', include: ['*.jar'])  
	    compile project(path: ':fitpolosupport')
	}

### 1.4	在工程初始化时导入sdk：

	public class BaseApplication extends Application {
	    @Override
	    public void onCreate() {
	        super.onCreate();
	        // 初始化
	        Fitpolo.init(this);
	    }
	}


## 2.function Introduction
- sdk中提供的方法包括：扫描设备、配对设备、发送队列命令（处理应答）、发送无队列命令（不处理应答）、打开关闭重连、获取蓝牙打开状态、获取设备连接状态、与设备断开连接等；
- 由于扫描设备和接收命令时是异步线程处理，所以建议所有方法在`Service`里调用，可保证app在后台时也能正常接收数据；
- 方法可通过`BluetoothModule.getInstance()`调用；
### 2.1	startScanDevice
	@Description 扫描设备
	public void startScanDevice(final ScanDeviceCallback callback) {}

回调函数`ScanDeviceCallback`：

	@Description 扫描设备回调
	public interface ScanDeviceCallback {
	    @Description 开始扫描
	    void onStartScan();
	
	   	@Description 扫描的设备
	    void onScanDevice(BleDevice device);
	
	    @Description 结束扫描
	    void onStopScan();
	}

- 在`onStartScan()`里做扫描前的准备工作；
- 在`onScanDevice(BleDevice device)`接收扫描到的设备，扫描到的设备包括MAC地址、名称、信号量和扫描记录；
- 在`onStopScan()`里做扫描后的处理工作；

获取四位校验码

	public String getVerifyCode(byte[] scanRecord)

入参：scanRecord，扫描到的device里的扫描记录scanRecord，得到4位校验码，用来做配对处理；

### 2.2	createBluetoothGatt
	@Description 配对设备
	public void createBluetoothGatt(Context context, String address, ConnStateCallback connCallBack) {}

入参：
1. 上下文；
2. 设备MAC地址；
3. 回调函数`ConnStateCallback`；

	@Description 前端展示连接回调
	public interface ConnStateCallback {
	    @Description 连接成功
	    void onConnSuccess();
	
	    @Description 连接失败
	    void onConnFailure(int errorCode);
	
	    @Description 断开连接
	    void onDisconnect();
	}

- `onConnSuccess()`表示连接成功；
- `onConnFailure(int errorCode)`表示连接失败；

连接失败错误码errorCode如下：

	public static final int CONN_ERROR_CODE_ADDRESS_NULL = 0;// 地址为空
	public static final int CONN_ERROR_CODE_BLUTOOTH_CLOSE = 1;// 蓝牙关闭
	public static final int CONN_ERROR_CODE_CONNECTED = 2;// 已连接
	public static final int CONN_ERROR_CODE_FAILURE = 3;// 连接失败

- `onDisconnect()`表示与设备断开连接；

### 2.3	setOpenReConnect

	@Description 设置重连
    public void setOpenReConnect(boolean openReConnect){}

- `openReConnect`为true，则打开重连，当连接失败或连接断开后，系统会执行连接线程，若蓝牙关闭，则30秒执行一次重连。若重连失败，则继续重连；
- `openReConnect`为false，则关闭重连

### 2.4	sendOrder

	@Description 发送命令
	public void sendOrder(OrderTask... orderTasks){}

- 可发送单个命令；
- 也可发送多个命令，命令按队列方式处理，先进先出；

抽象类命令，包含命令枚举、命令应答回调、命令应答结果；

	public abstract class OrderTask {
		private OrderEnum order;
	    private OrderCallback callback;
	    private BaseResponse response;
	}

1. OrderEnum

		public enum OrderEnum implements Serializable {
		    // 获取内部版本号
		    getInnerVersion,
		    // 设置系统时间
		    setSystemTime,
		    // 设置个人数据
		    setUserInfo,
		    // 设置闹钟
		    setBandAlarm,
			...
		｝

	- 不同的命令对应不同的枚举类型，当执行多个命令时，可根据类型判断应答的是哪个命令；

2. OrderCallback

		public interface OrderCallback {
			// 应答成功
		    void onOrderResult(OrderEnum order, BaseResponse response);
			// 应答超时
		    void onOrderTimeout(OrderEnum order);
			// 命令执行完成
		    void onOrderFinish();
		}

 	- `onOrderResult(OrderEnum order, BaseResponse response)`应答成功，可根据order判断是哪个命令结果；
	- `onOrderTimeout(OrderEnum order)`应答超时，可根据order判断是那个命令超时；
	- `onOrderFinish()`命令执行完毕，当队列中没有命令时，则回调该方法；

3. BaseResponse

		public class BaseResponse implements Serializable{
		    public int code;
		    public String msg;
		}

	code表示应答状态，如下：
 	
		// 获取命令状态码
	    public static final int ORDER_CODE_SUCCESS = 200;// 成功
	    public static final int ORDER_CODE_ERROR_TIMEOUT = 201;// 超时

OrderTask的子类：

	1.获取内部版本号
		InnerVersionTask
		返回结果后可判断手环是否支持同步当天数据，是否支持同步心率，是否支持同步未同步过的数据，方法如下：
		BluetoothModule.getInstance().isSupportTodayData();
		BluetoothModule.getInstance().isSupportHeartRate();
		BluetoothModule.getInstance().isSupportNewData();
	2.设置系统时间
		SystemTimeTask
	3.设置用户信息
		UserInfoTask
		入参需传入用户信息UserInfo
	4.设置闹钟数据
		BandAlarmTask
		入参需传入闹钟信息List<BandAlarm>
		public class BandAlarm {
		    public String time;// 时间，格式：HH:mm
		    // 状态
		    // bit[7]：0：关闭；1：打开；
		    // bit[6]：1：周日；
		    // bit[5]：1：周六；
		    // bit[4]：1：周五；
		    // bit[3]：1：周四；
		    // bit[2]：1：周三；
		    // bit[1]：1：周二；
		    // bit[0]：1：周一；
		    // ex：每周日打开：11000000；每周一到周五打开10011111；
		    public String state;
		    public int type;// 类型，0：吃药；1：喝水；3：普通；4：睡觉；5：吃药；6：锻炼
		｝
	5.设置单位制式
		UnitTypeTask
		入参需传入单位制式
		unitType// 0：中式；1：英式，默认中式
	6.设置显示时间格式
		TimeFormatTask
		入参需传入显示时间格式
		timeFormat;// 0：24；1：12，默认24小时制
	7.设置自动点亮屏幕
		AutoLightenTask
		入参需传入是否自动点亮屏幕
		autoLighten;// 0：打开；1：关闭，默认打开
	8.设置久坐提醒
		SitLongTimeAlertTask
		入参需传入久坐提醒信息SitLongTimeAlert
		public class SitLongTimeAlert {
		    public int alertSwitch; // 久坐提醒开关，1：开；0：关；
		    public String startTime;// 开始时间，格式：HH:mm;
		    public String endTime;// 结束时间，格式：HH:mm;
		｝
	9.设置上次显示
		LastShowTask
		入参需传入上次显示
		lastShow;// 1：打开；0：关闭
	10.设置心率监测间隔
		HeartRateIntervalTask
		入参需传入心率监测间隔
		heartRateInterval;// 0：关闭；1：10分钟；2：20分钟；3：30分钟
	11.设置功能显示
		FunctionDisplayTask
		入参需传入功能显示
		boolean[] functions;
	    // functions[0]：是否显示运动时长；
	    // functions[1]：是否显示运动消耗卡路里；
	    // functions[2]：是否显示运动运动距离；
	    // functions[3]：是否显示心率；
	    // functions[4]：是否显示步数；
	12.获取获取固件版本号
		FirmwareVersionTask
		返回结果后可查看手环固件版本
		BluetoothModule.getInstance().getFirmwareVersion()
	13.获取电量和记步总数
		BatteryDailyStepsCountTask
		返回结果后可查看手环电量
		BluetoothModule.getInstance().getBatteryQuantity()
	14.获取睡眠和心率总数
		SleepHeartCountTask
	15.获取记步数据
		DailyStepsTask
		返回结果后可查看手环中的全部记步数据
		BluetoothModule.getInstance().getDailySteps()
	16.获取睡眠数据
		DailySleepIndexTask
		返回结果后可查看手环中的全部睡眠数据
		BluetoothModule.getInstance().getDailySleeps()
	17.获取心率
		HeartRateTask
		返回结果后可查看手环中的全部心率数据
		BluetoothModule.getInstance().getHeartRates()
	18.获取今天的记步，睡眠，心率数据
		TodayDataTask
		返回结果后可查看手环中当天的记步、睡眠、心率数据
		BluetoothModule.getInstance().getDailySteps()
		BluetoothModule.getInstance().getDailySleeps()
		BluetoothModule.getInstance().getHeartRates()
	19.获取未同步的记步数据
		NewDailyStepsTask
		入参需传入时间戳
		lastSyncTime;// yyyy-MM-dd HH:mm
		返回结果后可查看时间戳后的记步数据
		BluetoothModule.getInstance().getDailySteps()
	20.获取未同步的睡眠记录数据
		NewDailySleepIndexTask
		入参需传入时间戳
		lastSyncTime;// yyyy-MM-dd HH:mm
		返回结果后可查看时间戳后的睡眠数据
		BluetoothModule.getInstance().getDailySleeps()
	21.获取未同步的心率数据
		NewHeartRateTask
		入参需传入时间戳
		lastSyncTime;// yyyy-MM-dd HH:mm
		返回结果后可查看时间戳后的心率数据
		BluetoothModule.getInstance().getHeartRates()
	22.设置手环震动
		ShakeBandTask
		默认震动2次，震动1秒停1秒
		无应答处理
	23.清除手环数据
		ClearBandDataTask
		无应答处理
	24.设置来电震动
		PhoneComingShakeTask
		入参需传入显示文案，是否是电话号码
		String showText;// 显示文案（电话号码or联系人）
    	boolean isPhoneNumber;// 是否是电话号码
		无应答处理
	25.设置短信震动
		SmsComingShakeTask
		入参需传入显示文案，是否是电话号码
		String showText;// 显示文案（电话号码or联系人）
    	boolean isPhoneNumber;// 是否是电话号码
		无应答处理

### 2.5	sendDirectOrder

直接发送命令，当命令无需应答时可用该方法，只支持单个命令的发送
	
	public void sendDirectOrder(OrderTask orderTask){}

### 2.6	isBluetoothOpen

判断蓝牙是否打开

	public boolean isBluetoothOpen(){}

### 2.7	isConnDevice

判断手环是否连接

	public boolean isConnDevice(Context context, String address){}
	
入参：address	手环MAC地址

### 2.8	disConnectBle

与手环断开连接

	public void disConnectBle() {}

