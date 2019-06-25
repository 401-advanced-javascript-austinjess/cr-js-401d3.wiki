# Enzyme With React

### Shallow Rendering
- One way to test within React is by shallow rendering. This is useful when you only want to test a single component. You can ensure that your tests aren't indirectly asserting on behavior of child components.

`shallow(<Component />)`

Example:
```
describe('<MyComponent />', () => {
  it('renders three <Foo /> components', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find(Foo)).to.have.lengthOf(3);
  });

  it('renders an `.icon-star`', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find('.icon-star')).to.have.lengthOf(1);
  });
});
```

### Static Rendering
- Static Rendering generates HTML from your React tree. The `render()` method uses a third part HTML parsing and traversal library **Cherrio**

Example:
```
describe('<Foo />', () => {
  it('renders three `.foo-bar`s', () => {
    const wrapper = render(<Foo />);
    expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);
  });

  it('rendered the title', () => {
    const wrapper = render(<Foo title="unique" />);
    expect(wrapper.text()).to.contain('unique');
  });
});
```

### Full Rendering
- Full Rendering is good when your components **interact with DOM APIs** or need to test components that are wrapped in **higher order components**
* Full Rendering actually mounts the component in the DOM, so tests can affect one another if they are using the same DOM in their test

Example:
```
describe('<Foo />', () => {
  it('calls componentDidMount', () => {
    sinon.spy(Foo.prototype, 'componentDidMount');
    const wrapper = mount(<Foo />);
    expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);
  });

  it('allows us to set props', () => {
    const wrapper = mount(<Foo bar="baz" />);
    expect(wrapper.props().bar).to.equal('baz');
    wrapper.setProps({ bar: 'foo' });
    expect(wrapper.props().bar).to.equal('foo');
  });
});
```