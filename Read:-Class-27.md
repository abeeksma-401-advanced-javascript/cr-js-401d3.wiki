## Shallow Rendering API
* Is useful to constrain testing to a component as a unit, and ensure  tests aren't indirectly asserting on behavior of child components. 
## Static Rendering API
* uses enzyme's render function to generate HTML from your React tree and analyzes the resulting HTML
* Render returns a wrapper, however it usees a 3rd party HTML parsing and traversal library
*`import React from 'react';
import { render } from 'enzyme';
import PropTypes from 'prop-types';

describe('<Foo />', () => {
  it('renders three `.foo-bar`s', () => {
    const wrapper = render(<Foo />);
    expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);
  });
`
## FULL rendering api
* is ideal for use cases where you have components that may interact with DOM apis or need to test components that are wrapped in higher order components
*requires that a full DOM API be available at the global scope. (meaning it must be run in a environments that looks like a browser environment)
*Full rendering actually mounts the component in the DOM 
*use .unmount() or something similar as cleanup if need be
## SET UP REACT APP
* npm install create-react-app
* create-react-app app-name
