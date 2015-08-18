Arbitrary shape (OE - optical element) in xrt is defined at `raycing.oes` (line 757):

        elif isinstance(self.shape, list):
            footprint = mpl.path.Path(self.shape)
            locState[:] = footprint.contains_points(np.array(zip(x, y)))
            locState[(locState == 0) & (y < surfPhysY[0])] = self.lostNum
            locState[locState == 0] = 3

so the actual shape is defined by a matplotlib.path module