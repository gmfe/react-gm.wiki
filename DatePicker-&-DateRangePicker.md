# 长这样
![datepicker](https://cloud.githubusercontent.com/assets/1010130/11181303/f7a3ca3a-8c9b-11e5-94e7-c711f9d2fe5c.gif)

# 用法
```js
// date 和 onChange 是必须的
// 因为DatePicker 是内置的，想要定制样式，可以传入 inputClassName ，可以满足需求了
var DatePickerWrap = React.createClass({
    getInitialState: function () {
        return {
            date: new Date()
        };
    },
    render: function () {
        return (
            <div>
                <DatePicker date={this.state.date} onChange={this.handleChange} inputClassName="">
                </DatePicker>
            </div>
        );
    },
    handleChange: function (date) {
        this.setState({
            date: date
        });
    }
});

var DaterangepickerWrap = React.createClass({
    getInitialState: function () {
        return {
            begin: new Date(),
            end: new Date()
        };
    },
    render: function () {
        return (
            <div>
                <DateRangePicker begin={this.state.begin} end={this.state.end} onChange={this.handleChange}></DateRangePicker>
            </div>
        );
    },
    handleChange: function (begin, end) {
        this.setState({
            begin: begin,
            end: end
        });
    }
});
```

# 然而，还可以这样
触发datepicker的是其他元素，非input
![image](https://cloud.githubusercontent.com/assets/1010130/11181212/7b37d2ac-8c9b-11e5-8a72-fde034bb8b2c.png)
```js
// 注意区别，需要target指定触发datepicker的元素
var DatePickerWrap = React.createClass({
    getInitialState: function () {
        return {
            date: new Date()
        };
    },
    render: function () {
        return (
            <div>
                <DatePicker date={this.state.date} onChange={this.handleChange}  target={() => this.refs.target}>
                    <span ref="target">{this.state.date + ''}</span>
                </DatePicker>
            </div>
        );
    },
    handleChange: function (date) {
        this.setState({
            date: date
        });
    }
});
```