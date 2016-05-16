# 长这样
![image](https://cloud.githubusercontent.com/assets/1010130/11180913/270d9344-8c99-11e5-8fda-0abcb3df4404.png)

# 用法

两个参数 selected onSelect 都不是必须的

```js
var CalendarWrap = React.createClass({
    getInitialState: function () {
        return {
            selected: new Date()
        };
    },
    render: function () {
        return (
            <div>
                <Calendar selected={this.state.selected} onSelect={this.handleSelect}>
                </Calendar>
            </div>
        );
    },
    handleSelect: function (date) {
        this.setState({
            selected: date
        });
        console.log(arguments);
    }
});
```