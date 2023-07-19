# 1. 随机生成中文名
```groovy
import java.util.Random

// 定义一个数组，包含常用的中文姓氏
def surnames = [
    '赵', '钱', '孙', '李', '周', '吴', '郑', '王', '冯', '陈',
    '褚', '卫', '蒋', '沈', '韩', '杨', '朱', '秦', '尤', '许'
    // 继续添加更多的姓氏...
]
def givenames = [
    '琼', '乾', '华', '峰', '英', '霞', '秀', '静', '兰', '翠',
    '文', '勇', '林', '芳', '丹', '珍', '红', '敏', '香', '玲',
    '芹', '萍', '玉', '雪', '娟', '荣', '娜', '志', '茜', '婷',
    '利', '涛', '宇', '晓', '涵', '青', '宁', '春', '海', '冬',
    '菲', '洁', '慧', '纯', '惠', '月', '斌', '贤', '忠', '兵',
    '萌', '诗'
    // 继续添加更多的名字...
]
// 从数组中随机选择一个姓氏
def randomSurname = surnames[new Random().nextInt(surnames.size())]
// 从数组中随机选择一个名字
def randomName = givenames[new Random().nextInt(givenames.size())]
// 将生成的随机中文名保存到JMeter变量中
vars.put("randomChineseName", randomSurname + randomName)
```